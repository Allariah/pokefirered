# FireRed rev101 (`pokefirered_sgb`) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [x]`) syntax for tracking.

**Goal:** Add `make firered_sgb` (`GAME_REVISION=101`) so the ROM is revision-1 Game Pak I/O and RFU, plus the GBA-safe Switch keep-list in `rev101.md`.

**Architecture:** Introduce `IS_SWITCH_ROM` (`REVISION == 10`) and `HAS_REV10_GBA_FIXES` (`10 || 101`). First retag every `REVISION >= 0xA` to `IS_SWITCH_ROM` so 101 compiles like rev1 (and 0/1/10 still match). Then promote only the keep-list sites to `HAS_REV10_GBA_FIXES`, splitting mixed files so Sloop SWIs never reach 101.

**Tech Stack:** pret/pokefirered, agbcc (`MODERN=0`), existing `Makefile` / `config.mk` / `gbafix`, C preprocessor `REVISION`.

## Global Constraints

- Spec: `/Users/nicky/Coding/PKMN/Untitled/rev101.md` (keep/drop table is binding).
- Inventory: `/Users/nicky/Coding/PKMN/Untitled/WorkingChanges.md`.
- Jobs: `JOBS=$(sysctl -n hw.ncpu 2>/dev/null || nproc)` — Darwin has no `nproc` (see `INSTALL.md`).
- `make firered_rev1 COMPARE=1` and `make firered_switch COMPARE=1` must keep matching after every task that touches shared guards.
- Never leave a raw `#if REVISION >= 0xA` that 101 could inherit.
- 101 uses `ld_script.ld`, not `ld_script_rev10.ld`. Do not add `firered_sgb.sha1`.
- Assembler has no `config.h`: use `.if REVISION == 10`, never `IS_SWITCH_ROM`.
- Do not commit unless the user asked for commits in that session; skip Task commit steps if so.

---

## File map

**Create:** none required (no new `.c`; `sloopsvc.c` stays empty on 101).

**Modify (build / identity):** `include/config.h`, `config.mk`, `Makefile`, `src/main.c`, `README.md`

**Modify (mechanical Sloop retag, then keep-list promote):** every file that currently has `REVISION >= 0xA` / `< 0xA` — listed in Tasks 2 and 4.

**Do not modify for 101 behavior:** `ld_script_rev10.ld`, `sym_*_rev10.txt`, `src/sloopsvc.c` body (only its `#if` wrapper), `src/berry_fix_program.c` (already unguarded).

---

### Task 1: Guard macros

**Files:**
- Modify: `include/config.h`

**Interfaces:**
- Produces: `REVISION_SWITCH`, `REVISION_SGB`, `IS_SWITCH_ROM`, `IS_SGB_ROM`, `HAS_REV10_GBA_FIXES`

- [x] **Step 1: Insert macros after the `global.h` include, before the NDEBUG block**

In `include/config.h`, immediately after `#include "global.h"`, add:

```c
// Revision 10 is the Switch/Sloop rerelease. Revision 101 is a GBA cart ROM
// (rev1 I/O + selected rev10 fixes). See rev101.md.
#define REVISION_SWITCH 10
#define REVISION_SGB    101

#define IS_SWITCH_ROM (REVISION == REVISION_SWITCH)
#define IS_SGB_ROM    (REVISION == REVISION_SGB)
#define HAS_REV10_GBA_FIXES (IS_SWITCH_ROM || IS_SGB_ROM)
```

- [x] **Step 2: Point the existing NDEBUG block at Switch only**

Replace:

```c
#if REVISION >= 0xA
#define NDEBUG
#endif

#if !defined(NDEBUG) || REVISION >= 0xA
```

with:

```c
#if IS_SWITCH_ROM
#define NDEBUG
#endif

#if !defined(NDEBUG) || IS_SWITCH_ROM
```

This preserves Switch matching (`NDEBUG` set, AGBPrint symbols still compiled) and leaves 101 on the rev1 assert path.

- [x] **Step 3: Confirm `REVISION` is still the compiler `-D` and that C files include `config.h` via `global.h`**

`Makefile` already has `-DREVISION=$(GAME_REVISION)`. No Makefile change in this task.

---

### Task 2: Make `>= 0xA` mean “Switch only”

After this task, `GAME_REVISION=101` must compile **like rev1**. Revisions 0, 1, and 10 stay equivalent to today.

**Files:** every C/H site matching `REVISION >= 0xA`, `REVISION < 0xA`, `REVISION >=  0xA`, plus asm/data:

- `include/sloopsvc.h`
- `include/overworld.h`
- `include/link_rfu.h`
- `include/librfu.h`
- `include/gba/isagbprint.h`
- `include/AgbRfu_LinkManager.h`
- `src/sloopsvc.c`
- `src/main.c` (except add a 101 build-date arm in Task 3)
- `src/intro.c`
- `src/title_screen.c`
- `src/save.c`
- `src/load_save.c`
- `src/start_menu.c`
- `src/naming_screen.c`
- `src/union_room.c`
- `src/union_room_chat.c`
- `src/union_room_battle.c`
- `src/union_room_player_avatar.c`
- `src/scrcmd.c`
- `src/script_menu.c`
- `src/link.c`
- `src/link_rfu_2.c`
- `src/link_rfu_3.c`
- `src/librfu_rfu.c`
- `src/AgbRfu_LinkManager.c`
- `src/wireless_communication_status_screen.c`
- `src/trade.c`
- `src/trade_scene.c`
- `src/cable_club.c`
- `src/field_fadetransition.c`
- `src/overworld.c`
- `src/battle_main.c`
- `src/battle_controller_player.c`
- `src/task.c`
- `src/menu.c`
- `src/string_util.c`
- `src/fldeff_poison.c`
- `src/post_battle_event_funcs.c`
- `src/isagbprn.c`
- `data/battle_anim_scripts.s`

**Interfaces:**
- Consumes: `IS_SWITCH_ROM` from Task 1
- Produces: 101 ≡ rev1 behavior; 10 still Sloop

- [x] **Step 1: Record the current hit count**

Run:

```bash
rg -n 'REVISION\s*(>=|<)\s*0xA' --glob '*.{c,h,s}' | wc -l
```

Keep the number. After this task it must be **0**.

- [x] **Step 2: Apply these exact substitutions in C/H (not assembler)**

| Find | Replace |
|---|---|
| `#if REVISION >= 0xA` | `#if IS_SWITCH_ROM` |
| `#if REVISION >=  0xA` | `#if IS_SWITCH_ROM` |
| `#if REVISION < 0xA` | `#if !IS_SWITCH_ROM` |
| `#if defined(BUGFIX) \|\| REVISION >= 0xA` | `#if defined(BUGFIX) \|\| IS_SWITCH_ROM` |
| `#if REVISION >= 0xA \|\| defined(UBFIX)` | `#if IS_SWITCH_ROM \|\| defined(UBFIX)` |
| `#if !defined(NDEBUG) \|\| REVISION >= 0xA` | `#if !defined(NDEBUG) \|\| IS_SWITCH_ROM` |
| `#if defined(NDEBUG) && !(REVISION >= 0xA)` | `#if defined(NDEBUG) && !IS_SWITCH_ROM` |
| `#if REVISION >= 0xA && !MODERN` | `#if IS_SWITCH_ROM && !MODERN` |

Leave `#elif REVISION == 0xA` in `src/main.c` as-is until Task 3.

- [x] **Step 3: Assembler / battle anim**

In `data/battle_anim_scripts.s` replace:

```asm
.if REVISION >= 0xA
```

with:

```asm
.if REVISION == 10
```

(Explosion duration is **not** on the 101 keep-list.)

- [x] **Step 4: Verify no leftover `>= 0xA` in C/H/asm**

Run:

```bash
rg -n 'REVISION\s*(>=|<)\s*0xA' --glob '*.{c,h,s,inc}'
```

Expected: empty. In particular, `data/battle_anim_scripts.s` `Move_EXPLOSION` must use `.if REVISION == 10`, not `.if REVISION >= 0xA` (101 would inherit Switch duration `5` instead of rev1 `8`).

- [x] **Step 5: Matching check (rev1 + switch still equivalent)**

Run (requires agbcc / tools already installed per `INSTALL.md`):

```bash
make tidy
make -j"$JOBS" firered_rev1 COMPARE=1
make -j"$JOBS" firered_switch COMPARE=1
```

Expected: both SHA-1 compares succeed. If tools are missing, stop and install them; do not skip this once a toolchain exists.

---

### Task 3: `firered_sgb` target and 101 identity

**Files:**
- Modify: `config.mk`
- Modify: `Makefile`
- Modify: `src/main.c`
- Modify: `README.md`

**Interfaces:**
- Consumes: `REVISION_SGB` 101
- Produces: `pokefirered_sgb.gba`, header revision 101, build-date string from `rev101.md`

- [x] **Step 1: Name the ROM `_sgb`**

In `config.mk`, after the `GAME_REVISION == 10` block, add:

```make
ifeq ($(GAME_REVISION),101)
  BUILD_NAME  := $(BUILD_NAME)_sgb
endif
```

Do **not** add a `GAME_REVISION == 101` linker exception. Existing `ifeq ($(GAME_REVISION),10)` already sends only Switch to `ld_script_rev10.ld`.

- [x] **Step 2: Friendly make target and tidy list**

In `Makefile`, next to `firered_switch`:

```make
firered_sgb:             ; @$(MAKE) GAME_VERSION=FIRERED GAME_REVISION=101
leafgreen_sgb:           ; @$(MAKE) GAME_VERSION=LEAFGREEN GAME_REVISION=101
```

Add `firered_sgb leafgreen_sgb` to `ALL_BUILDS` so `make tidy` deletes `pokefirered_sgb.gba`:

```make
ALL_BUILDS := firered firered_rev1 firered_rev10 firered_sgb leafgreen leafgreen_rev1 leafgreen_rev10 leafgreen_sgb
ALL_BUILDS += $(ALL_BUILDS:%=%_modern)
```

Do **not** add `compare_firered_sgb` or `firered_sgb.sha1`.

- [x] **Step 3: Build date for 101**

In `src/main.c`, extend the non-modern date ladder:

```c
#if REVISION == 0
const char BuildDateTime[] = "2004 04 26 11:20";
#elif REVISION == 1
const char BuildDateTime[] = "2004 07 20 09:30";
#elif REVISION == 0xA
const char BuildDateTime[] = "2025 12 19 15:38 22afedd9";
#elif REVISION == 101
const char BuildDateTime[] = "2026 08 18 rev101-sgb";
#endif //REVISION
```

Leave `OtherBuildDateTime[]` under `IS_SWITCH_ROM && !MODERN` only.

- [x] **Step 4: README bullet**

In `README.md`, after the switch ROM bullets, add:

```markdown
* **pokefirered_sgb.gba** — unofficial GBA cart build (`GAME_REVISION=101`): rev1 hardware I/O plus selected rev10 fixes. See `rev101.md`.
```

- [x] **Step 5: Build the target**

```bash
make -j"$JOBS" firered_sgb
```

Expected: `pokefirered_sgb.gba` exists. Header revision byte is 101 (`gbafix -r101`).

- [x] **Step 6: Prove 101 is still “rev1-like” (no Sloop yet)**

Default builds do **not** emit `build/firered_sgb/src/sloopsvc.s` or `.i` (`KEEP_TEMPS ?= 0`; the C recipe pipes cc1 → as). Step 5 leaves `build/firered_sgb/src/sloopsvc.o` newer than `src/sloopsvc.c`, so a later `KEEP_TEMPS=1` make skips the C recipe and never writes listing files — remove the stale `.o` before listing checks (or run Step 5 with `KEEP_TEMPS=1` instead).

After `make firered_sgb`, verify with at least one of:

```bash
# Preferred: assembly listing (C recipe writes build/firered_sgb/src/sloopsvc.s when KEEP_TEMPS=1)
# Non-recursive: pass GAME_VERSION/GAME_REVISION directly, not extra goals on firered_sgb.
rm -f build/firered_sgb/src/sloopsvc.o
make -j"$JOBS" GAME_VERSION=FIRERED GAME_REVISION=101 KEEP_TEMPS=1
test -f build/firered_sgb/src/sloopsvc.s || { echo 'FAIL: expected sloopsvc.s'; exit 1; }
if rg -q '\bsvc\b|\bswi\b' build/firered_sgb/src/sloopsvc.s; then echo 'FAIL: Sloop mnemonic in sloopsvc.s'; exit 1; fi
```

```bash
# Or: disassemble the object (works after make firered_sgb with default KEEP_TEMPS=0; no listing files required)
test -f build/firered_sgb/src/sloopsvc.o || { echo 'FAIL: sloopsvc.o missing'; exit 1; }
if arm-none-eabi-objdump -d build/firered_sgb/src/sloopsvc.o | rg -q '\bsvc\b|\bswi\b'; then echo 'FAIL: svc/swi in sloopsvc.o'; exit 1; fi
```

```bash
# Or: preprocessed source (same rm + KEEP_TEMPS=1 rebuild writes sloopsvc.i)
rm -f build/firered_sgb/src/sloopsvc.o
make -j"$JOBS" GAME_VERSION=FIRERED GAME_REVISION=101 KEEP_TEMPS=1
test -f build/firered_sgb/src/sloopsvc.i || { echo 'FAIL: expected sloopsvc.i'; exit 1; }
if rg -q 'svc_|swi[[:space:]]' build/firered_sgb/src/sloopsvc.i; then echo 'FAIL: Sloop call in sloopsvc.i'; exit 1; fi
```

Also:

```bash
rg -n 'ProgramFlashSectorAndVerify' src/save.c
```

Expected: every check above passes (no `svc`/`swi` in the 101 `sloopsvc` artifact). `TryWriteSector` still contains `ProgramFlashSectorAndVerify` on the `!IS_SWITCH_ROM` path.

Also confirm title-screen Berry Fix is compiled (`!IS_SWITCH_ROM` around `KEYSTROKE_BERRY_FIX` in `src/title_screen.c`).

---

### Task 4: Promote the keep-list to `HAS_REV10_GBA_FIXES`

Only the sites in `rev101.md` §4 keep-list and §6. Do not promote whole files.

**Files:**
- Modify: `src/post_battle_event_funcs.c` (tickets)
- Modify: `src/battle_main.c` (roamer `#if` only — not the pre-init multi-battle wait)
- Modify: `src/task.c`
- Modify: `src/menu.c`
- Modify: `src/librfu_rfu.c` (the two `UBFIX` inits only)
- Modify: `src/wireless_communication_status_screen.c` (counting only — Task 5 splits `svc_53`)
- Modify: `src/link.c` (LinkTest tester cluster only — Task 5 splits the rest)

**Interfaces:**
- Consumes: `HAS_REV10_GBA_FIXES`
- Produces: 101 gains tickets + logic fixes + link-test strip

- [x] **Step 1: Hall of Fame tickets**

In `src/post_battle_event_funcs.c` replace `#if IS_SWITCH_ROM` around the ticket block with:

```c
#if HAS_REV10_GBA_FIXES
        if (!CheckBagHasItem(ITEM_AURORA_TICKET, 1))
        {
             AddBagItem(ITEM_AURORA_TICKET, 1);
             FlagSet(FLAG_ENABLE_SHIP_BIRTH_ISLAND);
             FlagSet(FLAG_RECEIVED_AURORA_TICKET);
             AddBagItem(ITEM_MYSTIC_TICKET, 1);
             FlagSet(FLAG_ENABLE_SHIP_NAVEL_ROCK);
             FlagSet(FLAG_RECEIVED_MYSTIC_TICKET);
        }
#endif
```

Keep the Switch ribbon-vs-first-HoF logic as-is (`rev101.md`).

- [x] **Step 2: Roamer (do not touch the other `battle_main.c` Switch wait)**

`ReturnFromBattleToOverworld` only:

```c
#if defined(BUGFIX) || HAS_REV10_GBA_FIXES
            if ((gBattleOutcome == B_OUTCOME_WON) || gBattleOutcome == B_OUTCOME_CAUGHT || gBattleOutcome == B_OUTCOME_DREW)
#else
            if ((gBattleOutcome & B_OUTCOME_WON) || gBattleOutcome == B_OUTCOME_CAUGHT)
#endif
```

Leave `CB2_PreInitMultiBattle`’s `IsLinkTaskFinished()` under `IS_SWITCH_ROM`.

- [x] **Step 3: `DestroyTask` and yes/no guards**

`src/task.c`:

```c
#if HAS_REV10_GBA_FIXES
    if (taskId >= NUM_TASKS) return;
#endif
```

`src/menu.c` both yes-no guards: `HAS_REV10_GBA_FIXES`.

**Already unconditional — do not touch:** `src/event_object_movement.c` `GetAvailableObjectEventId` and `src/battle_message.c` `TryGetStatusString` have **no** `REVISION` guards on disk; the fixed loops already compile for every revision. Do not wrap them in `HAS_REV10_GBA_FIXES` or reconstruct `#if`/`#else`.

- [x] **Step 4: librfu NULL inits**

Both sites in `src/librfu_rfu.c`:

```c
#if HAS_REV10_GBA_FIXES || defined(UBFIX)
    struct RfuTgtData *target_p = NULL;
#else
    struct RfuTgtData *target_p;
#endif
```

and the same pattern for `u8 *llFrameSize_p = NULL`.

Do **not** promote `LIBRFU_VERSION`, `svc_44`/`svc_47`/search wrappers, or `lsFixedCount` — those stay `IS_SWITCH_ROM`.

- [x] **Step 5: Confirm cosmetics stayed Switch-only**

These must still be `IS_SWITCH_ROM` (or asm `REVISION == 10`):

- `src/fldeff_poison.c` (`data[1] += 2`)
- `src/string_util.c` (`gUnknownStringVar[12]`)
- `src/main.c` / `src/intro.c` black palettes
- `data/battle_anim_scripts.s` Explosion duration
- `include/config.h` `NDEBUG`

---

### Task 5: Split mixed files

**Files:**
- Modify: `src/wireless_communication_status_screen.c`
- Modify: `src/link.c`
- Modify: `src/link_rfu_2.c`

**Interfaces:**
- Consumes: both macros
- Produces: 101 has 7.5 counting + 7.6 strip; no `svc_51`/`svc_53`/`svc_62`; `sRfuAPIBuffer` stays EWRAM

- [x] **Step 1: Wireless status screen — table rows + counting cluster, one drop**

After Task 2, promote these `sActivityGroupInfo` rows to `HAS_REV10_GBA_FIXES`:

- Pokémon Jump / Berry Crush / Berry Pick (`GROUPTYPE_TOTAL` vs `NUM_GROUPTYPES`)
- Record Corner (`GROUPTYPE_TOTAL` vs `NUM_GROUPTYPES`)

In `UpdateCommunicationCounts`, promote the **entire rev10 counting control-flow cluster** together — not a hybrid. All four sites must use `HAS_REV10_GBA_FIXES` (site 2 uses `defined(BUGFIX) || HAS_REV10_GBA_FIXES`) so 101 gets Switch 7.5 counting, not rev1 polarity with a partial fix:

**Site 1 — `HaveCountsChanged` polarity (lines ~489–499):**

```c
#if HAS_REV10_GBA_FIXES
    if (HaveCountsChanged(groupCountBuffer, prevGroupCounts))
#else
    if (!HaveCountsChanged(groupCountBuffer, prevGroupCounts))
    {
        if (activitiesUpdated == TRUE)
            return TRUE;
        else
            return FALSE;
    }
#endif
```

**Site 2 — total bucket add (line ~507):**

```c
                                #if defined(BUGFIX) || HAS_REV10_GBA_FIXES
                                     + groupCounts[GROUPTYPE_TOTAL] // Missing count for activities not in above groups
                                #endif
```

**Site 3 — force activities refresh (lines ~512–514):**

```c
#if HAS_REV10_GBA_FIXES
        activitiesUpdated = TRUE;
#endif
```

**Site 4 — return value (lines ~517–521):**

```c
#if HAS_REV10_GBA_FIXES
    return activitiesUpdated;
#else
    return TRUE;
#endif
```

Leave as `IS_SWITCH_ROM`:

```c
#if IS_SWITCH_ROM
        if (JOY_NEW(A_BUTTON) || JOY_NEW(B_BUTTON) || svc_53())
#else
        if (JOY_NEW(A_BUTTON) || JOY_NEW(B_BUTTON))
#endif
```

- [x] **Step 2: `src/link.c` — strip full LinkTest cluster on 101, keep Sloop UX on 10 only**

After Task 2, `src/link.c` has many independent `#if IS_SWITCH_ROM` blocks. Promote **all** of the following to `HAS_REV10_GBA_FIXES` together (7.6 strip — omit testers on 101, same as Switch). Do not promote a subset.

| ~line | Site |
|---|---|
| ~92 | `gLinkTestBGInfo` COMMON global |
| ~171 | `LinkTest_PrintHex` prototype |
| ~179 | `sLinkTestFontPal` / `sLinkTestFontGfx` incbin |
| ~194 | `sASCIITestPrint` |
| ~268 | `InitLinkTestBG` / `LoadLinkTestBgGfx` (whole “Gone in this rev” `#else` body) |
| ~322 | `InitLinkTestBG(...)` call in `LinkTestScreen` |
| ~435, ~445 | `LinkTest_PrintHex` calls |
| ~491 | `SetLinkDebugValues` use in `LinkTestProcessKeyInput` |
| ~1069 | `LinkTest_PrintNumChar` / `PrintChar` / `PrintHex` / `PrintString` definitions |
| ~1138 | `Task_PrintTestData` body |
| ~1166 | `SetLinkDebugValues` definition |

Leave as `IS_SWITCH_ROM` (not testers):

| ~line | Site |
|---|---|
| ~71 | `gLinkFiller1` (rev1 COMMON layout; 101 keeps fillers) |
| ~102 | `gLinkFiller4` / `gLinkFiller5` |
| ~1428 | `ClearFieldCallback()` |
| ~1444 | `gWirelessCommType = 3` when not disconnected |
| ~1517 | `svc_IncrementLinkError` |
| ~1521, ~1540, ~1563 | link-error UX (`sLinkErrorBuffer.disconnected \|\| gWirelessCommType != 0`; `gWirelessCommType == 2 \|\| 3` branches) |
| ~1652 | `svc_51` in `HandleLinkConnection` |
| ~1670 | `RfuSoftReset` / `RfuReloadSave` |

- [x] **Step 3: `src/link_rfu_2.c` — buffer stays EWRAM on 101**

After Task 2’s mechanical retag, `sRfuAPIBuffer` is **two separate `#if` blocks** (~lines 80–89). Do **not** merge them into one if/else. 101 must compile the first `#else` (EWRAM `static`) and omit the `COMMON_DATA` definition:

```c
#if IS_SWITCH_ROM
#else
static u32 sRfuAPIBuffer[RFU_API_BUFF_SIZE_RAM / 4];
#endif
...
#if IS_SWITCH_ROM
COMMON_DATA u32 sRfuAPIBuffer[RFU_API_BUFF_SIZE_RAM / 4] = {0};
#endif
```

Do **not** change either block to `HAS_REV10_GBA_FIXES`.

All RFU timeout / `rfu_LMAN_establishConnection` / `RfuReloadSave` / `RfuSoftReset` blocks stay `IS_SWITCH_ROM`.

- [x] **Step 4: Sweep for leaked `svc_` on the 101 path**

```bash
rg -n 'svc_' src include --glob '*.{c,h}' | rg -v 'sloopsvc' 
```

Every remaining `svc_` call site must be inside `#if IS_SWITCH_ROM` (or `sloopsvc.c` / `sloopsvc.h` themselves). If a call sits under `HAS_REV10_GBA_FIXES`, that is a bug — move it back.

---

### Task 6: Final verification

**Files:**
- Test: build outputs only

- [x] **Step 1: Matching ROMs unchanged**

```bash
make tidy
make -j"$JOBS" firered_rev1 COMPARE=1
make -j"$JOBS" firered_switch COMPARE=1
```

Expected: SHA-1 OK for both.

- [x] **Step 2: SGB ROM builds and has revision 101**

```bash
make -j"$JOBS" firered_sgb
```

Expected: `pokefirered_sgb.gba`. `gbafix` ran with `-r101`.

- [x] **Step 3: No Sloop SWIs in SGB objects**

Do not use `rg 'swi[[:space:]]+(0x4…'` — this toolchain’s objdump may not match that pattern (false negative).

After `make firered_sgb`:

```bash
test -f build/firered_sgb/src/sloopsvc.o || { echo 'FAIL: sloopsvc.o missing'; exit 1; }
if arm-none-eabi-objdump -d build/firered_sgb/src/sloopsvc.o | rg -q '\bsvc\b|\bswi\b'; then echo 'FAIL: svc/swi in sloopsvc.o'; exit 1; fi
```

Then scan **all** SGB objects for Sloop-range immediates (decimal 64–98, hex `0x40`–`0x62`). Match mnemonics `svc` or `swi` with hex or decimal immediates:

```bash
if find build/firered_sgb -name '*.o' -print0 | xargs -0 arm-none-eabi-objdump -d | rg -q '\b(svc|swi)\b.*(0x4[0-9a-fA-F]|0x5[0-9a-fA-F]|0x6[0-2]|[[:space:]]+(6[4-9]|[7-9][0-9]|98)\b)'; then echo 'FAIL: Sloop-range svc/swi in SGB objects'; exit 1; fi
echo 'OK: no Sloop-range svc/swi'
```

Expected: both checks pass. If `sloopsvc.c` is compiled out, `sloopsvc.o` has no `svc`/`swi` in its text section. Do not append `|| echo OK` — any match must fail the step.

- [x] **Step 4: Spec checklist (manual / grep)**

| Spec item | Check |
|---|---|
| Flash I/O | `!IS_SWITCH_ROM` path in `TryWriteSector` still has `ProgramFlashSectorAndVerify` |
| Soft reset wait | `!IS_SWITCH_ROM` around `rfu_waitREQComplete` in `src/main.c` |
| Berry Fix | `!IS_SWITCH_ROM` around `KEYSTROKE_BERRY_FIX` |
| Tickets | `HAS_REV10_GBA_FIXES` in `EnterHallOfFame` |
| No filter | `svc_BadWordCheck` only under `IS_SWITCH_ROM` |
| Cable-first menu | `script_menu.c` wireless-first list is `IS_SWITCH_ROM` |
| Roamer / DestroyTask / yes-no | `HAS_REV10_GBA_FIXES` |
| Object-event / status string | **already unconditional** — no `#if` on disk; do not wrap |
| Poison / explosion / black fade / 12-byte string / NDEBUG | still `IS_SWITCH_ROM` or asm `== 10` |
| Linker | `GAME_REVISION=101` uses `ld_script.ld` (Makefile `ifeq ($(GAME_REVISION),10)` false) |
| No leftover `>= 0xA` | `rg 'REVISION\s*(>=|<)\s*0xA' --glob '*.{c,h,s,inc}'` empty (includes `data/battle_anim_scripts.s` `Move_EXPLOSION`; must be `.if REVISION == 10`, not `>= 0xA`) |

- [ ] **Step 5: Optional hardware smoke (not blocking if no cart)**

On mGBA **without** Sloop: boot `pokefirered_sgb.gba`, confirm no “unimplemented syscall”, title-screen B+Select still opens Berry Fix, save still writes (emulator flash), HoF still grants tickets if tested.

---

## Spec coverage

| `rev101.md` requirement | Task |
|---|---|
| Guard split / 101 must not inherit `>= 0xA` | 1–2 |
| `_sgb` name, header 101, rev1 linker, no sha1 | 3 |
| 4.2 / 5 / 6.1 / 6.3 / 6.4 / 6.5 / 7–7.4 / 10 / 11 rev1 paths | 2 (then not promoted) |
| 6.2 tickets | 4 |
| 8 logic fixes | 4 |
| 7.5 counting vs `svc_53` | 5 |
| 7.6 strip vs EWRAM buffer | 5 |
| 8 cosmetics stay Switch | 4 Step 5 |
| Berry Fix preserved | 2 + 6 |
| Compare rev1 + switch | 2, 6 |
| 12.6 retag dual guards | 2 then 4 |

## Placeholder scan

No TBD. Build-date string is specified. Keep-list code is inlined. Mixed-file splits name the exact macros.
