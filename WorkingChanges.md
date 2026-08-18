# Working changes: `pokefirered_rev1.gba` vs `pokefirered_switch.gba`

This note is a working inventory of what actually changes when pret/pokefirered is built as **FireRed revision 1** versus the **Nintendo Switch rerelease ROM** (internally revision 10 / `0xA`).

Both images are produced from the same source tree. The Switch ROM is not a remake of maps, Pokémon data, or scripts. It is a new GBA revision that matches the 2025 Switch rerelease: emulator syscalls, policy hooks, a rewritten save path, wireless-adapter retuning, and a handful of shipped bugfixes.

Repo state at the time of this write-up: pret/pokefirered `c75f35230` (cloned from https://github.com/pret/pokefirered.git). The revision-10 matching work landed in [PR #722](https://github.com/pret/pokefirered/pull/722) (`8f00ac8fe Add revision 10 changes`).

---

## 1. How the two ROMs are produced

| Make target | Defines | Output | Matching SHA-1 |
|---|---|---|---|
| `make firered_rev1` | `GAME_VERSION=FIRERED` `GAME_REVISION=1` | `pokefirered_rev1.gba` | `dd5945db9b930750cb39d00c84da8571feebf417` |
| `make firered_switch` | `GAME_VERSION=FIRERED` `GAME_REVISION=10` | `pokefirered_switch.gba` | `baa452d0b24629dd7782cfc07a8984085dde1311` |

`GAME_REVISION` is injected everywhere that matters:

- C preprocessor: `-DREVISION=$(GAME_REVISION)`
- assembler: `--defsym REVISION=$(GAME_REVISION)`
- ROM header: `gbafix … -r$(GAME_REVISION)` (header revision byte is `0x01` vs `0x0A`)
- output name: `config.mk` maps revision `1` → `_rev1` and revision `10` → `_switch`
- linker: revision 10 uses `ld_script_rev10.ld` plus `sym_{bss,common,ewram}_rev10.txt`

There is **no** convenience target `firered_switch_modern`. Matching the Switch ROM requires the historical agbcc toolchain (`MODERN=0`).

CI compares both images (`.github/workflows/build.yml` jobs “Compare FireRed rev1” and “Compare FireRed rev10”).

---

## 2. ROM identity

Build-date strings in `src/main.c`:

| Build | `BuildDateTime[]` | Extra string |
|---|---|---|
| rev1 | `"2004 07 20 09:30"` | none |
| switch | `"2025 12 19 15:38 22afedd9"` | `"2025 12 19 16:01"` as `OtherBuildDateTime[]` |

The trailing `22afedd9` on the Switch date looks like an internal VCS id, not a pret commit.

`LIBRFU_VERSION` is also bumped: **1024** on rev1, **1028** on switch (`include/librfu.h`).

The header title and game code stay `POKEMON FIRE` / `BPRE`. Only the revision byte changes.

---

## 3. How the decomp encodes the delta

Almost every behavioral difference is gated on:

```c
#if REVISION >= 0xA
```

`0xA` is 10 decimal. Revision 1 therefore compiles the `#else` / `#if REVISION < 0xA` side.

New files that are empty stubs on rev1 and live code on switch:

- `src/sloopsvc.c`
- `include/sloopsvc.h`

New matching infrastructure used only by the switch build:

- `ld_script_rev10.ld`
- `sym_bss_rev10.txt`
- `sym_common_rev10.txt`
- `sym_ewram_rev10.txt`
- `firered_switch.sha1` / `leafgreen_switch.sha1`

`sloopsvc.o` is linked in **both** linker scripts. On rev1 the translation unit compiles to nothing because the whole file is `#if REVISION >= 0xA`.

---

## 4. Sloop emulator ABI (the core difference)

The Switch ROM is intended to run on Nintendo’s **Sloop** GBA emulator (the same family used by Switch Online GBA). pret named the target `firered_switch` instead of `firered_rev10` so people would not treat it as “the latest GBA ROM”: it issues software interrupts that real hardware and ordinary emulators do not implement.

All of that is concentrated in `src/sloopsvc.c`. Wrappers issue `swi 0x40`–`0x62` (not a contiguous range) and clobber `r0`–`r3`.

### 4.1 Syscall map

| Wrapper | SWI | Called from | Purpose (from comments / call sites) |
|---|---|---|---|
| `svc_40` / `svc_41` | `0x40` / `0x41` | unreferenced | Toggle an emulator flag (default true / false). |
| `svc_47` | `0x47` | `rfu_REQ_configGameData` | Push host RFU game data + username to the emulator. |
| `svc_42` | `0x42` | `rfu_REQ_startSearchChild` | Start child search. |
| `svc_49` | `0x49` | `rfu_LMAN_manager_entity` | Search-child timing / keep-alive. |
| `svc_45_rfu_link_status` | `0x45` | `rfu_REQ_startSearchParent`, `rfu_STC_readParentCandidateList` | Pass `gRfuLinkStatus` to the emulator. |
| `svc_4a` | `0x4a` | `rfu_LMAN_REQ_callback` | Search-parent timing / keep-alive. |
| `svc_43` | `0x43` | `rfu_REQ_startConnectParent` | Connect to parent (PID in `r0`). |
| `svc_44` | `0x44` | `rfu_REQ_stopMode` and related | Stop RFU mode. |
| `svc_53` | `0x53` | wireless status screen | Extra “exit this screen” signal (OR’d with A/B). |
| `svc_51` | `0x51` | `HandleLinkConnection` | Emulator-driven disconnect / reload request. |
| `svc_4b` | `0x4b` | RFU main + Union Room spawn | Bit0 = exit spawn early; bit1 = reseed RNG from trainer id. |
| `svc_WriteSector` | `0x48` | `TryWriteSector` | Write a save sector via the emulator. |
| `svc_ReplaceSector` | `0x56` | `HandleReplaceSector` | Replace a save sector via the emulator. |
| `svc_FinishSave` | `0x4c` | save completion paths | Flush the save (`fopen`/`fwrite`/`fclose` on the host). |
| `svc_CommsAllowedByParentalControls` | `0x54` | Union Room yes/no + list menus | Returns 0 if Switch parental controls deny “free communication”. |
| `svc_BadWordCheck` | `0x4d` | naming screen, Union Room chat | Profanity filter. Converts Pokémon charset → ASCII, SWI, converts back. |
| `svc_4f` | `0x4f` | link-group leader/join tasks | Link-group state notify. |
| `svc_50` | `0x50` | `Task_TryJoinLinkGroup` | OR’d into `gReceivedRemoteLinkPlayers`. |
| `svc_SetSaveBlock2` | `0x55` | `InitMainCallbacks`, `MoveSaveBlocks_ResetHeap` | Tell the emulator where `SaveBlock2` lives (used for `optionsButtonMode` / L=A). |
| `svc_stubbed` | none | first line of `AgbMain` | Empty hook. |
| `svc_SetStarter` | `0x57` | `ScrCmd_givemon` when party is empty | Telemetry: which starter was picked. |
| `svc_SetActivity` | `0x61` | `Task_StartActivity` | Telemetry: current Union Room / link activity. |
| `svc_IncrementLinkError` | `0x62` | `CB2_PrintErrorMessage` | Increment an emulator-side link-error counter. |

Because these SWIs are unimplemented on a real GBA / mGBA / VBA, **the Switch ROM is not a drop-in replacement for rev1 on hardware**.

### 4.2 Soft-reset path

On rev1, A+B+Start+Select does `rfu_REQ_stopMode(); rfu_waitREQComplete(); DoSoftReset();`.

On switch, `rfu_waitREQComplete()` is skipped (`src/main.c`). The emulator owns RFU teardown.

---

## 5. Save path is no longer flash I/O

This is the largest non-wireless behavioral change.

On rev1, `TryWriteSector` / `HandleReplaceSector` program and verify Game Pak flash. On switch they **always succeed** after a Sloop syscall and never touch `ProgramFlashSectorAndVerify` / `EraseFlashSector` / `ProgramFlashByte`.

After `HandleSavingData` (and after link-full-save / start-menu save / trade-end save) the ROM calls `svc_FinishSave()` so the host can persist the file.

Knock-on effects:

- Trade-end save (`CB2_SaveAndEndTrade`) skips the 5-frame inter-sector delay. Comment: the emulator writes synchronously, so the delay is wasted.
- Link-full-save and several other tasks grow extra `IsLinkTaskFinished()` waits around the new flush.
- `gSaveBlock2`’s address is reported to the emulator whenever save blocks are moved on the heap.

Flash is still *read* through the original load path. The matching ROM keeps the flash library linked; it just does not use it to commit a save.

---

## 6. Player-facing gameplay / policy

These are the changes a player would actually notice.

### 6.1 Profanity filter

Implemented **in the ROM**, not as an emulator patch, but the word list itself lives in the emulator (`swi 0x4d`).

- Naming screen (`MainState_PressedOKButton`): if `svc_BadWordCheck` returns 0, `SaveInputText()` is skipped, so the previous / default name is kept.
- Union Room chat send and “register text at row” always run the filter on the buffer (they still send; the buffer may have been rewritten in place).

`svc_BadWordCheck` round-trips through a 256-byte ASCII scratch buffer (`sBadWordAsciiString`).

### 6.2 Event tickets after Hall of Fame

In `EnterHallOfFame`, after at least one Champion Ribbon is granted, revision 10 does:

- `AddBagItem(ITEM_AURORA_TICKET)` + `FLAG_ENABLE_SHIP_BIRTH_ISLAND` + `FLAG_RECEIVED_AURORA_TICKET`
- `AddBagItem(ITEM_MYSTIC_TICKET)` + `FLAG_ENABLE_SHIP_NAVEL_ROCK` + `FLAG_RECEIVED_MYSTIC_TICKET`

…but only if the bag does not already contain an Aurora Ticket.

The decomp comment flags a logic mismatch: the gift is tied to “gave at least one Champion Ribbon this visit”, not strictly “first Hall of Fame ever”. Repeat HoF visits that still have an unribboned party member can theoretically re-enter this block; the `CheckBagHasItem` guard stops duplicate items.

Rev1 still requires Mystery Gift / events for those tickets.

### 6.3 Berry-fix key combo removed

On the title screen, rev1 can hold a key combo to jump to the Berry Fix screen. Revision 10 deletes that branch entirely. Comment: “Berry fix trigger has been removed.”

### 6.4 Cable vs wireless menu order

`sMultichoiceList_Link_Wireless` swaps the first two options:

- rev1: Game Link Cable, then Wireless
- switch: Wireless, then Game Link Cable

Comment: wireless is the default because Sloop always emulates it.

### 6.5 Link-error UX

`CB2_PrintErrorMessage`:

- Always reports the error to the emulator (`svc_IncrementLinkError`).
- Treats **any** wireless comm type as the “disconnected / move closer” error, not only `sLinkErrorBuffer.disconnected`.
- The “press A to return to title” prompt also appears for `gWirelessCommType == 3` (rev1 only checked `== 2`).

If `svc_51()` fires during `HandleLinkConnection`, the ROM closes the link and either:

- **Mystery Gift** (`Task_MysteryGift` active) → `RfuSoftReset()`
- otherwise → `RfuReloadSave()`

That is why `Task_MysteryGift` was un-`static`’d in `src/mystery_gift_menu.c` (and prototyped from `src/link.c`): revision 10 needs to see whether that task is running.

---

## 7. Wireless / Union Room / RFU

This is the bulk of the line count in PR #722 (`src/union_room.c` +493, `src/link_rfu_3.c` +204, `src/link_rfu_2.c` +162, `src/link.c` +100, `src/AgbRfu_LinkManager.c` +82).

The original GBA RFU (Wireless Adapter) protocol is still there, but it is wrapped, retimed, and instrumented so Sloop can fake the adapter.

### 7.1 Timeouts and recovery windows

| Constant / field | rev1 | switch |
|---|---|---|
| `PCSWITCH_SP_PERIOD` | 40 frames | 65 frames |
| RFU `linkRecovery_period` | 600 | 720 |
| RFU `NI_failCounter_limit` | 300 | 480 |
| `Task_WaitForLinkPlayerConnection` timeout | 300 frames | 480 frames |
| `rfu_LMAN_establishConnection` period | (old value) | 360 |
| parent/child switch `connect_period` rand modulus | (old) | `rand % 285` |

`lman.connect_period_initial` is a new Link Manager field used with `svc_49` / `svc_4a` so the emulator can stretch search windows instead of letting them expire immediately.

`rfu_LMAN_forceChangeSP` gains a `bool8 child` argument on switch and early-outs of some states when `child` is false.

### 7.2 Link-task gating

Many “start the next link step as soon as the fade ends” checks become “fade done **and** `IsLinkTaskFinished()`”. That shows up in:

- pre-init multi battle
- battle-end callbacks
- cable-club wireless battle / trade
- record mixing return
- trade cancel
- Union Room battle fade
- link full save

This is matching work for a host that completes RFU work on a different cadence than a real adapter.

### 7.3 Parental controls

Union Room chat is treated as “free communication”:

- accepting a join-chat request
- accepting an activity request that is chat
- choosing chat from the Union Room list menu

If `svc_CommsAllowedByParentalControls()` returns 0, the ROM behaves as if the player pressed No / Cancel.

### 7.4 Activity telemetry and spawn

- `svc_SetActivity` is called when a Union Room activity starts (and when viewing a trainer card).
- `svc_4b` can skip spawning a group leader (emulator says “exit early”).
- New spawn state `UNION_ROOM_SPAWN_OUT_SOON` (value 3). Revision 10 splits “currently fading out” from “already gone”, instead of collapsing both to `SPAWN_OUT`.
- `svc_4f` is sprinkled through leader confirm / disconnect / join-group states.

### 7.5 Wireless status screen

- Pokémon Jump / Berry Crush / Berry Pick / Record Corner are counted under `GROUPTYPE_TOTAL` instead of the invalid `NUM_GROUPTYPES` index (a real Emerald-era bugfix that shipped here).
- Total communicating people includes that `GROUPTYPE_TOTAL` bucket (`BUGFIX \|\| REVISION >= 0xA`).
- The screen can be dismissed by `svc_53()` as well as A/B.
- The “have counts changed?” polarity is inverted: rev10 updates the displayed counts when they *have* changed; rev1’s condition was the opposite (a matching quirk / bug that revision 10 repaired).

### 7.6 Debug / test code stripped

`src/link.c` compiles out a pile of link-test printers and helpers (`LinkTest_PrintHex`, etc.) on revision 10. Comments in the PR say “all references to this are gone anyway”.

`sRfuAPIBuffer` moves from EWRAM `static` (rev1) to COMMON (switch), which is one reason the COMMON/BSS symbol scripts differ.

---

## 8. Bugfixes and robustness that shipped in revision 10

These compile on switch even without pret’s `BUGFIX`/`UBFIX` flags. Several were later also marked `UBFIX` in pret (`d559eb56c`) so modern/non-matching builds can take them too.

| Location | rev1 behavior | switch behavior |
|---|---|---|
| `ReturnFromBattleToOverworld` (roamer) | `gBattleOutcome & B_OUTCOME_WON` — Roar/`PLAYER_TELEPORTED` (5) falsely counts as a win and deactivates the roamer | exact compare against WON / CAUGHT / DREW |
| `DestroyTask` | no bounds check | returns if `taskId >= NUM_TASKS` |
| `DestroyYesNoMenu` | can double-free window `0xFF` | bails if id is `0xFF`, then sets id to `0xFF` |
| `GetAvailableObjectEventId` | loop + inner `!active` break | loop condition is `active`, matching the Emerald style |
| `TryGetStatusString` | copies 8 bytes, breaks on EOS inside the body | stops the `for` when EOS is seen |
| `Task_FieldPoisonEffect` | `data[1] += 1` | `data[1] += 2` (faster poison pulse) |
| librfu locals `target_p`, `llFrameSize_p` | uninitialized before some paths | initialized to `NULL` |
| `NDEBUG` | FireRed retail left asserts in | `#define NDEBUG` in `include/config.h`. AGBPrint **symbols** are still present; `AgbMain` still calls `AGBPrintInit()`. |

**Note (current tree):** `GetAvailableObjectEventId` and `TryGetStatusString` are **not** behind `#if REVISION >= 0xA` on disk — the fixed loops compile for rev0, rev1, and switch alike. They are not 101 keep-list promotion work.

Boot palette: both `AgbMain` and the copyright screen fade from **black** on switch, **white** on rev1. This is a presentation change (and avoids a white flash on the emulator window), not a logic fix.

Explosion battle anim (`Move_EXPLOSION` in `data/battle_anim_scripts.s`): the complex palette-blend duration argument changes from `8` to `5`.

`gUnknownStringVar` shrinks from 16 bytes to 12 (`src/string_util.c`). That is a matching size change, not a new feature.

---

## 9. Memory / link-script differences

`ld_script_rev10.ld` vs `ld_script.ld` is small but load-bearing:

- Uses `sym_*_rev10.ld` instead of the rev0/rev1 symbol scripts.
- Moves `librfu_stwi.o` and `librfu_rfu.o` **earlier** in `.text` (right after `window_8bpp`), and `librfu_rfu.o(.rodata)` earlier too.
- Drops the DWARF debug section dump at the end of the script.
- `librfu_intr.o` stays near the flash/syscall cluster; `librfu_stwi`/`librfu_rfu` do not.

COMMON extras on rev10: `union_room.o` plus sloop data (`gSvc47Params`, `gSloopRfuLinkStatus`). BSS extras: `librfu_rfu.o`, `librfu_stwi.o`. `sRfuAPIBuffer` living in COMMON instead of EWRAM is the other big layout shift.

EWRAM symbol files are the same length; the interesting deltas are COMMON/BSS and object order.

---

## 10. Telemetry hooks (emulator-side, ROM-initiated)

The ROM does not send Nintendo telemetry itself. It **notifies Sloop**, which can. The hooks that exist in this tree:

- starter species when `givemon` runs on an empty party
- current Union Room / link activity
- save-block2 pointer (options / L=A)
- link-error increments
- RFU game data / usernames / link status blobs (`svc_47`, `svc_45`)

Anything more granular (party contents, play time, etc.) would live in the emulator, not in these GBA sources.

---

## 11. File-level inventory

Touched by the revision-10 matching commit (58 files, +3102 / −78), grouped by job:

**Build / identity:** `Makefile`, `config.mk`, `README.md`, `.github/workflows/build.yml`, `firered_switch.sha1`, `leafgreen_switch.sha1`

**Sloop ABI:** `src/sloopsvc.c`, `include/sloopsvc.h`

**Link layout:** `ld_script.ld`, `ld_script_rev10.ld`, `sym_bss.txt`, `sym_bss_rev10.txt`, `sym_common.txt`, `sym_common_rev10.txt`, `sym_ewram_rev10.txt`

**Boot / main:** `src/main.c`, `src/intro.c`, `src/title_screen.c`, `include/config.h`, `include/gba/isagbprint.h`, `src/isagbprn.c`, `src/task.c`

**Save:** `src/save.c`, `src/load_save.c`, `src/start_menu.c`

**Policy / overworld:** `src/naming_screen.c`, `src/post_battle_event_funcs.c`, `src/scrcmd.c`, `src/script_menu.c`, `src/overworld.c`, `include/overworld.h`, `src/menu.c`, `src/string_util.c`, `src/field_fadetransition.c`, `src/fldeff_poison.c`, `src/event_object_movement.c`

**Battle:** `src/battle_main.c`, `src/battle_controller_player.c`, `src/battle_message.c`, `data/battle_anim_scripts.s`

**Link / RFU / Union Room:** `src/link.c`, `src/link_rfu_2.c`, `src/link_rfu_3.c`, `src/librfu_rfu.c`, `src/AgbRfu_LinkManager.c`, `include/librfu.h`, `include/link_rfu.h`, `include/AgbRfu_LinkManager.h`, `include/constants/union_room.h`, `src/union_room.c`, `src/union_room_chat.c`, `src/union_room_battle.c`, `src/union_room_player_avatar.c`, `src/cable_club.c`, `src/trade.c`, `src/trade_scene.c`, `src/wireless_communication_status_screen.c`, `src/mystery_gift_menu.c`

---

## 12. Practical implications for working in this tree

1. **Do not treat `firered_switch` as “latest FireRed”.** It will not boot usefully on a GBA or on stock emulators; they hit unimplemented SWIs.
2. **Default `make` is still revision 0.** You must pass `firered_rev1` or `firered_switch` (or `GAME_REVISION=…`) explicitly.
3. **Shared content is shared.** Maps, species, items, scripts, and most engine code are identical. If a change is not under `#if REVISION >= 0xA` / `#if REVISION < 0xA` / `#elif REVISION == 0xA`, it will appear in both ROMs.
4. **Rev1-only code still exists** for things revision 10 deleted (Berry Fix title combo, link-test printers, flash program/verify, wait-for-REQ-complete on soft reset).
5. **Matching switch requires `ld_script_rev10.ld`.** Mixing rev10 C objects with the rev1 linker script will not reproduce the SHA-1.
6. When porting a pret `BUGFIX` that revision 10 already shipped, check whether the guard is already `defined(BUGFIX) || REVISION >= 0xA` so you do not double-apply it.

---

## 13. One-screen summary

`pokefirered_rev1.gba` is the 2004-07-20 US revision 1 cart image.

`pokefirered_switch.gba` is the 2025-12-19 Switch rerelease image: same game, header revision `0x0A`, Sloop SWI glue, host-side saves, in-ROM profanity filter, post-HoF Mystic/Aurora tickets, no Berry Fix combo, wireless-first menus, retimed RFU/Union Room, parental-control gates on chat, starter/activity telemetry, and a short list of engine bugfixes. It is a matched pair with the Sloop emulator, not a standalone GBA ROM.
