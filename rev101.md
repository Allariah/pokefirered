# rev101 — `pokefirered_sgb.gba`

A GBA-cartridge ROM: **FireRed revision 1 hardware paths**, plus a **selected subset of revision 10 (Switch) improvements** that do not need Sloop.

Naming:

- **101** in the header is a cosmetic nod: revision **10 − 1**, i.e. “rev1 with 10’s (GBA-safe) changes.”
- **`_sgb`** in the filename is a nod to the GBC-era Super Game Boy / SGB-labeled carts. It does **not** mean Super Game Boy hardware support.

This document is the source of truth for what 101 is allowed to compile. Companion inventory of *all* rev1-vs-10 deltas: `WorkingChanges.md`.

Agreed against pret/pokefirered `c75f35230` / [PR #722](https://github.com/pret/pokefirered/pull/722).

---

## 1. Identity

| | rev1 | switch (rev 10) | **sgb (rev 101)** |
|---|---|---|---|
| Make target | `make firered_rev1` | `make firered_switch` | `make firered_sgb` |
| `GAME_REVISION` | `1` | `10` | `101` |
| Output | `pokefirered_rev1.gba` | `pokefirered_switch.gba` | `pokefirered_sgb.gba` |
| Header revision byte | `0x01` | `0x0A` | `0x65` (101) |
| Linker script | `ld_script.ld` | `ld_script_rev10.ld` | **`ld_script.ld` (rev1)** |
| Matching SHA-1 | `dd5945db…` | `baa452d0…` | **none** (custom ROM, `COMPARE=0`) |
| Runs on real GBA / flash cart | yes | no (unimplemented SWIs) | **yes** |
| `LIBRFU_VERSION` | 1024 | 1028 | **1024** |

`BuildDateTime[]` for 101 is **new**, not copied from 10:

```c
#elif REVISION == 101
const char BuildDateTime[] = "2026 08 18 rev101-sgb";
```

No `OtherBuildDateTime[]` (that string exists only to match the Switch ROM).

LeafGreen can take the same `GAME_REVISION=101` as `pokeleafgreen_sgb.gba` for free; FireRed is the required target.

---

## 2. Why `GAME_REVISION=101` is a trap without a guard split

Almost every Switch delta is currently:

```c
#if REVISION >= 0xA
```

`0xA` is 10. **101 > 10**, so a naive `firered_sgb` with `GAME_REVISION=101` would compile **the entire Switch ROM**: Sloop SWIs, host-side save, profanity `swi 0x4d`, parental controls, RFU retiming. First unimplemented `swi` on a cart is a hang.

`#if defined(BUGFIX) || REVISION >= 0xA` does **not** double-apply a fix (it is one block). It **does** mean 101 would inherit those sites automatically — which is only correct **after** Sloop-only sites have been narrowed to `REVISION == 10`.

---

## 3. Clean encoding

Add to `include/config.h` (C only; `REVISION` is already `-D`’d by the Makefile):

```c
#define REVISION_SWITCH 10   /* Sloop / Nintendo Switch rerelease */
#define REVISION_SGB    101  /* GBA cart: rev1 I/O + selected rev10 fixes */

#define IS_SWITCH_ROM (REVISION == REVISION_SWITCH)
#define IS_SGB_ROM    (REVISION == REVISION_SGB)

/* GBA-safe rev10 behavior that both 10 and 101 should compile. */
#define HAS_REV10_GBA_FIXES (IS_SWITCH_ROM || IS_SGB_ROM)
```

Rewrite rules (must preserve matching for revisions **0, 1, and 10**):

| Old guard | New guard | Who compiles it |
|---|---|---|
| `#if REVISION >= 0xA` (Sloop / host I/O / RFU retune / cosmetics) | `#if IS_SWITCH_ROM` | 10 only |
| `#if REVISION < 0xA` | `#if !IS_SWITCH_ROM` | 0, 1, **and 101** |
| `#elif REVISION == 0xA` (build date, etc.) | stay `== 10` / `IS_SWITCH_ROM` | 10 only |
| `#if defined(BUGFIX) \|\| REVISION >= 0xA` (keep-list fixes) | `#if defined(BUGFIX) \|\| HAS_REV10_GBA_FIXES` | modern, 10, **101** |
| `#if REVISION >= 0xA \|\| defined(UBFIX)` | `#if HAS_REV10_GBA_FIXES \|\| defined(UBFIX)` | same |
| Assembler `.if REVISION >= 0xA` | `.if REVISION == 10` | 10 only (no `config.h` in asm) |

Do **not** introduce `ld_script_rev10.ld` for 101. Makefile already special-cases `GAME_REVISION == 10` only; 101 falls through to `ld_script.ld`.

Do **not** add `firered_sgb.sha1` or a `compare_firered_sgb` matching job.

---

## 4. Agreed keep / drop table

Numbered items refer to `WorkingChanges.md`.

| Item | Switch behavior | **101 decision** |
|---|---|---|
| **4.2** Soft reset | Skip `rfu_waitREQComplete()` | **rev1** — keep the wait |
| **5** Save path | `svc_WriteSector` / `ReplaceSector` / `FinishSave`; never program flash | **rev1** — Game Pak flash I/O |
| **6.1** Profanity filter | `svc_BadWordCheck` (`swi 0x4d`) | **drop** (hangs on hardware) |
| **6.2** HoF Mystic + Aurora tickets | Gift on Champion Ribbon grant if bag lacks Aurora Ticket | **keep** (Switch logic as-is, including the ribbon-vs-first-HoF quirk) |
| **6.3 / 12.4** Berry Fix | Title-screen B+Select **removed** | **rev1 — preserve the trigger** |
| **6.4** Link menu order | Wireless first | **rev1** — Game Link Cable first |
| **6.5** Link-error UX | `svc_51` / `svc_62`, Mystery Gift soft-reset, treat all wireless as “move closer” | **rev1** |
| **7 / 7.1** RFU timeouts, `connect_period_initial`, `rfu_LMAN_forceChangeSP(child)` | Sloop retune | **rev1** |
| **7.2** Extra `IsLinkTaskFinished()` gates | Emulator cadence | **rev1** |
| **7.3** Parental controls (`svc_54`) | Auto-decline Union Room chat | **rev1** (must not exist) |
| **7.4** `svc_SetActivity`, `svc_4b`/`svc_4f`/`svc_50`, `UNION_ROOM_SPAWN_OUT_SOON` | Emulator spawn / telemetry | **rev1** |
| **7.5** Wireless status screen | Counting fixes **and** `svc_53` dismiss | **keep counting fixes only**; **drop `svc_53()`** |
| **7.6** Strip unused LinkTest debug cluster | Dead code gone (BG info, font assets, print helpers, `Task_PrintTestData`, `SetLinkDebugValues`, etc.); also `sRfuAPIBuffer` EWRAM→COMMON | **keep the full strip**; **do not move `sRfuAPIBuffer`** (stay EWRAM) |
| **8** Engine bugfixes | See §5 | **keep GBA-safe logic fixes**; **drop cosmetics** |
| **9** Linker / symbols | `ld_script_rev10.ld`, COMMON/BSS extras | **rev1 script**; no new `sym_*_rev101` unless a keep-list change actually adds a global (none expected) |
| **10** Telemetry | `svc_SetStarter`, `svc_SetSaveBlock2`, RFU blobs | **none** — rev1 pathing |
| **11** Switch-only files | `sloopsvc.c` live on 10 | **rev1 pathing** — `sloopsvc.c` stays an empty stub on 101 (`#if IS_SWITCH_ROM`) |
| **12.6** Dual `BUGFIX \|\| REVISION >= 0xA` | One block, no double-apply | **re-tag to `HAS_REV10_GBA_FIXES`**; never leave raw `>= 0xA` |

### 7.5 split (must not take the whole `#if`)

Keep on 101:

- `ACTIVITY_POKEMON_JUMP` / `BERRY_CRUSH` / `BERRY_PICK` / `RECORD_CORNER` use `GROUPTYPE_TOTAL` instead of invalid `NUM_GROUPTYPES`
- In `UpdateCommunicationCounts`, promote the full rev10 counting cluster to `HAS_REV10_GBA_FIXES` (after Task 2 retag), all together:
  1. **`HaveCountsChanged` polarity** (~489–499): `#if HAS_REV10_GBA_FIXES` → `if (HaveCountsChanged(...))` vs `#else` early-return when counts unchanged
  2. **Total-bucket add** (~507): `#if defined(BUGFIX) || HAS_REV10_GBA_FIXES` → `+ groupCounts[GROUPTYPE_TOTAL]`
  3. **Activities refresh** (~512–514): `#if HAS_REV10_GBA_FIXES` → `activitiesUpdated = TRUE;`
  4. **Return value** (~517–521): `#if HAS_REV10_GBA_FIXES` → `return activitiesUpdated;` vs `#else` `return TRUE;`

Drop on 101:

- `svc_53()` as an extra way to leave the screen (A/B only, like rev1)

### 7.6 split (LinkTest tester cluster)

Promote **all** of these to `HAS_REV10_GBA_FIXES` together (101 omits the same tester dead code as Switch):

| ~line | Site |
|---|---|
| ~92 | `gLinkTestBGInfo` COMMON global |
| ~171 | `LinkTest_PrintHex` prototype |
| ~179 | `sLinkTestFontPal` / `sLinkTestFontGfx` incbin |
| ~194 | `sASCIITestPrint` |
| ~268 | `InitLinkTestBG` / `LoadLinkTestBgGfx` (`#else` body) |
| ~322 | `InitLinkTestBG(...)` call |
| ~435, ~445 | `LinkTest_PrintHex` calls |
| ~491 | `SetLinkDebugValues` use |
| ~1069 | `LinkTest_PrintNumChar` / `PrintChar` / `PrintHex` / `PrintString` |
| ~1138 | `Task_PrintTestData` body |
| ~1166 | `SetLinkDebugValues` definition |

Stay `IS_SWITCH_ROM`:

| ~line | Site |
|---|---|
| ~71 | `gLinkFiller1` |
| ~102 | `gLinkFiller4` / `gLinkFiller5` — 101 keeps rev1 COMMON fillers |
| ~1428 | `ClearFieldCallback()` |
| ~1444 | `gWirelessCommType = 3` when not disconnected |
| ~1517 | `svc_IncrementLinkError` |
| ~1521, ~1540, ~1563 | link-error UX |
| ~1652 | `svc_51` |
| ~1670 | `RfuSoftReset` / `RfuReloadSave` |

### 8 split

**Keep (work on GBA, real bugs / UB):**

| Site | Fix |
|---|---|
| `src/battle_main.c` `ReturnFromBattleToOverworld` | Roamer: exact `WON` / `CAUGHT` / `DREW`, not `gBattleOutcome & B_OUTCOME_WON` |
| `src/task.c` `DestroyTask` | `if (taskId >= NUM_TASKS) return;` |
| `src/menu.c` `DestroyYesNoMenu` | Ignore window id `0xFF`; set id to `0xFF` after destroy |
| `src/librfu_rfu.c` | Init `target_p` / `llFrameSize_p` to `NULL` |

**Already on all revisions (no guard change for 101):**

| Site | Note |
|---|---|
| `src/event_object_movement.c` `GetAvailableObjectEventId` | Emerald-style `active` loop — **no** `#if REVISION` on disk; rev0/1/10/101 all compile the fixed loop |
| `src/battle_message.c` `TryGetStatusString` | EOS in the `for` condition — **no** `#if REVISION` on disk; already unconditional |

**Drop (cosmetics / matching-only / emulator presentation):**

| Site | Why not 101 |
|---|---|
| `Task_FieldPoisonEffect` `data[1] += 2` | Faster flash, not a bug |
| `Move_EXPLOSION` blend duration `8 → 5` | Anim matching |
| Boot / copyright fade white → black | Sloop window; GBA keeps rev1 white |
| `gUnknownStringVar` 16 → 12 | Matching size only |
| `#define NDEBUG` | Rev1 left asserts in; 101 follows rev1 |
| `gGameVersion` `__attribute__((aligned(4)))` | Switch matching |

---

## 5. Berry Fix (6.3 / 12.4) — preserve, do not “implement into save”

Rev10 did **not** bake a berry-glitch patch into FRLG’s own save.

It only `#if REVISION >= 0xA`’d out the title-screen trigger (`KEYSTROKE_BERRY_FIX` = B+Select). `src/berry_fix_program.c` has **no** revision guards and is still linked on Switch. That file is a **multiboot sender**: it uploads `gMultiBootProgram_BerryGlitchFix_*` over a **link cable** to Ruby/Sapphire to patch *their* RTC berry glitch.

On a flash cart that entry point is still useful. 101 must compile the rev1 `#else` (i.e. `!IS_SWITCH_ROM`).

---

## 6. Net keep-list (what 101 has that rev1 does not)

1. Hall of Fame Mystic Ticket + Aurora Ticket (+ ship / received flags), Switch logic.
2. Wireless status-screen **counting** fixes (not `svc_53`).
3. Section 8 logic/UB fixes listed above (excluding the two already-unconditional loops).
4. Full LinkTest debug/tester cluster stripped from `src/link.c` (see §7.6 split).

Everything else in `WorkingChanges.md` §§4–7, 9–11 stays on the rev1 side: flash, RFU timing, Union Room protocol, Berry Fix combo, cable-first menu, white boot fade, EWRAM `sRfuAPIBuffer`, no Sloop objects in COMMON.

---

## 7. Implementation order (summary)

Full task breakdown: `docs/superpowers/plans/2026-08-18-firered-sgb-rev101.md`.

1. Add the macros in `config.h`.
2. Mechanically rewrite `REVISION >= 0xA` / `< 0xA` to `IS_SWITCH_ROM` / `!IS_SWITCH_ROM` (and asm `== 10`). Revisions 0/1/10 must still match. After this, **101 behaves like rev1** except header byte and build date.
3. Add `make firered_sgb` (`GAME_REVISION=101`, `BUILD_NAME=…_sgb`). No rev10 linker branch.
4. Prove 101 has **zero** Sloop SWIs (`svc_` / `swi 0x4`–`0x62` in sgb objects), still has Berry Fix + flash program/verify.
5. Promote keep-list sites from `IS_SWITCH_ROM` to `HAS_REV10_GBA_FIXES` (and split mixed files: wireless status screen, `link.c`, `link_rfu_2.c`, `battle_main.c`).
6. Re-compare `firered_rev1` and `firered_switch` SHA-1s. `firered_sgb` is not a matching target.

---

## 8. Mixed files (do not retag the whole file as one bucket)

These files contain **both** Sloop-only and keep-list code:

| File | Keep on 101 (`HAS_REV10_GBA_FIXES`) | Stay Switch-only (`IS_SWITCH_ROM`) |
|---|---|---|
| `src/wireless_communication_status_screen.c` | `sActivityGroupInfo` `GROUPTYPE_TOTAL` rows; `UpdateCommunicationCounts` sites 1–4 (polarity, total-bucket add, `activitiesUpdated`, return) | `svc_53()` dismiss |
| `src/link.c` | Full LinkTest tester cluster (§7.6 — BG info, font assets, print helpers, `Task_PrintTestData`, `SetLinkDebugValues`, etc.) | `gLinkFiller1` / `gLinkFiller4` / `gLinkFiller5`; `svc_IncrementLinkError`; `svc_51`; wireless error UX; `ClearFieldCallback`; `gWirelessCommType = 3`; `RfuSoftReset` / `RfuReloadSave` |
| `src/link_rfu_2.c` | none of the RFU retune | Timeouts; two-block `sRfuAPIBuffer` (EWRAM `#else` + `COMMON_DATA` only on Switch); `RfuReloadSave` / `RfuSoftReset` |
| `src/battle_main.c` | Roamer outcome compare | Pre-init multi-battle `IsLinkTaskFinished()` |
| `src/save.c` | nothing | Flash bypass, `svc_FinishSave`, extra `IsLinkTaskFinished` in `Task_LinkFullSave` |
| `src/main.c` | nothing from 10 | `OtherBuildDateTime`, `svc_stubbed`, skip REQ wait, `svc_SetSaveBlock2`, black palettes, `NDEBUG` print path |
| `include/config.h` | macros only | `#define NDEBUG` stays `IS_SWITCH_ROM` |

`src/mystery_gift_menu.c` already un-`static`’d `Task_MysteryGift` for **all** revisions (needed so Switch `link.c` can see it). Leave it; changing it back would break rev1 matching.

---

## 9. Acceptance

101 is done when:

- `make firered_rev1 COMPARE=1` and `make firered_switch COMPARE=1` still match.
- `make firered_sgb` produces `pokefirered_sgb.gba` with header revision `101`.
- SGB objects contain no `svc_*` / Sloop `swi 0x40`–`0x62`.
- `TryWriteSector` still calls `ProgramFlashSectorAndVerify`.
- Title screen still accepts B+Select Berry Fix.
- Soft reset still calls `rfu_waitREQComplete()`.
- `EnterHallOfFame` still grants the two tickets (keep-list).
- Roamer / `DestroyTask` / yes-no / librfu-NULL / status-screen counting fixes compile.
- `GetAvailableObjectEventId` / `TryGetStatusString` fixes are already unconditional (no promotion step).
- Poison flash, explosion duration, boot fade, `gUnknownStringVar` size, `NDEBUG` match **rev1**, not 10.
