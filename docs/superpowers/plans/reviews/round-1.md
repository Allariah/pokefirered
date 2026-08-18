# Round findings (raw)

Reviewer model: Grok 4.6 Fast. Isolated. No severity assigned by the reviewer.

### Finding
- **Location:** Plan Task 2 file list; Task 4 Steps 3 and files; Task 6 Step 4 checklist — `src/event_object_movement.c` (`GetAvailableObjectEventId`) and `src/battle_message.c` (`TryGetStatusString`)
- **Why it breaks / risks:** The plan treats these as `REVISION >= 0xA` sites to retag and then promote to `HAS_REV10_GBA_FIXES`. On disk there is no revision guard. Both keep-list bodies already compile for every revision. A Task 4 worker who wraps the current loop/EOS `for` in `#if HAS_REV10_GBA_FIXES` (with or without a reconstructed `#else`) changes revisions 0 and 1, which today contain the “fixed” code unconditionally.
- **Evidence:** `GetAvailableObjectEventId` is `for (i = 0; i < OBJECT_EVENTS_COUNT && gObjectEvents[i].active; i++)` with no `REVISION`/`BUGFIX` guard (`src/event_object_movement.c` around 1489–1511). `TryGetStatusString` is `for (i = 0; i < 8 && *src != EOS; i++)` with no revision guard (`src/battle_message.c` around 1784–1793). Repo-wide `REVISION` grep has no hits in either file. `include/config.h` / Task 2’s real `>= 0xA` files do not include them.

### Finding
- **Location:** Plan Task 5 Step 1 — `src/wireless_communication_status_screen.c` `UpdateCommunicationCounts` (`HaveCountsChanged` polarity)
- **Why it breaks / risks:** The plan tells the worker the polarity plus the total-bucket add are `defined(BUGFIX) || HAS_REV10_GBA_FIXES`. That is only true of the `+ groupCounts[GROUPTYPE_TOTAL]` line. Polarity is a separate `#if REVISION >= 0xA` / `#else` whose `#else` contains extra braces and early returns; two further `#if REVISION >= 0xA` guards (`activitiesUpdated = TRUE` and `return activitiesUpdated`) are part of the same Switch control flow. Promoting only the `BUGFIX` add, or only the polarity `#if` without the return pair, leaves 101 on a hybrid that is neither rev1 nor the 7.5 Switch polarity.
- **Evidence:** Lines 489–499: `#if REVISION >= 0xA` `if (HaveCountsChanged(...))` vs `#else` `if (!HaveCountsChanged(...)) { if (activitiesUpdated) return TRUE; else return FALSE; }`. Line 507: `#if defined(BUGFIX) || REVISION >= 0xA` only on the `+ groupCounts[GROUPTYPE_TOTAL]` add. Lines 512–514 and 517–521: separate `#if REVISION >= 0xA` for `activitiesUpdated = TRUE` and `return activitiesUpdated` / `return TRUE`. Task 5 Step 1 does not name those last two sites.

### Finding
- **Location:** Plan Task 5 Step 3 — `src/link_rfu_2.c` `sRfuAPIBuffer`
- **Why it breaks / risks:** The plan states the buffer “must remain” a single `#if IS_SWITCH_ROM` / `#else` pair (COMMON vs `static`). That text is not in the file. The declaration is two separate `#if REVISION >= 0xA` blocks. A worker searching for the plan snippet will not find it; merging or retagging the wrong block can put 101 on COMMON (spec 7.6 forbids moving the buffer) or leave a duplicate symbol.
- **Evidence:** Lines 80–83: `#if REVISION >= 0xA` / `#else` `static u32 sRfuAPIBuffer[...]` / `#endif`. Lines 87–89: a second `#if REVISION >= 0xA` `COMMON_DATA u32 sRfuAPIBuffer[...] = {0};` `/ `#endif`. No combined if/else exists.

### Finding
- **Location:** Plan Task 3 Step 6 — `build/firered_sgb/src/sloopsvc.s` and `build/firered_sgb/src/sloopsvc.c`
- **Why it breaks / risks:** The plan uses those paths to prove 101 has no live Sloop SWI body. Default `KEEP_TEMPS` is 0; the C recipe pipes assembler to `as` and never writes a `.s` listing. The `.c` is not copied into `build/`. The `rg` is redirected to `/dev/null` and `|| true`, so a missing listing is treated as success.
- **Evidence:** `config.mk`: `KEEP_TEMPS ?= 0`. `Makefile` 305–307 (`KEEP_TEMPS` ≠ 1): `$(CC1) ... -o - - | ... | $(AS) ... -o $@ -`. Listings are only written in the `KEEP_TEMPS=1` branch (309–312). `OBJ_DIR := $(BUILD_DIR)/$(BUILD_NAME)` holds `.o`/`.d`, not `src/sloopsvc.c`.

### Finding
- **Location:** Plan Task 6 Step 3 — `arm-none-eabi-objdump -d` piped to `rg ... 'swi[[:space:]]+(0x4[0-9a-fA-F]|0x5[0-9a-fA-F]|0x6[0-2])'`
- **Why it breaks / risks:** Acceptance is `OK: no Sloop SWI` if that regex does not match. Thumb dump from this toolchain’s `arm-none-eabi-objdump -d` is typically `svc 64`, `swi 64`, or `svc 0x00000040`, not `swi 0x40`. The `&& echo FAIL || echo OK` form then prints OK even when `sloopsvc.c`’s `swi 0x40`–`0x62` are present in `.o` files.
- **Evidence:** `Makefile` sets `PREFIX := arm-none-eabi-` and `OBJDUMP := $(PREFIX)objdump`. Sloop wrappers are GNU `asm volatile("swi 0x40")` (and neighbors) in `src/sloopsvc.c`. The regex requires the literal mnemonic `swi` plus a short `0x4x`/`0x5x`/`0x6[0-2]` token; it does not match `svc`, decimal immediates, or `0x00000040`.
