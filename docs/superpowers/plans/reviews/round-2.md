# Round findings (raw)

Reviewer model: Grok 4.6 Fast. Isolated. No severity assigned by the reviewer.

### Finding
- **Location:** Plan Task 3 Step 6, third verification command (`make … firered_sgb KEEP_TEMPS=1 build/firered_sgb/src/sloopsvc.o`)
- **Why it breaks / risks:** `firered_sgb` is a recursive convenience target. Extra goals on that command line are built by the **parent** make, which still has default `GAME_REVISION=0` / `BUILD_NAME=firered`. The parent pattern rule is `build/firered/src/%.o`, not `build/firered_sgb/src/%.o`, so make has no rule for the path the plan names. The `GAME_REVISION=101` sub-make never receives the `sloopsvc.o` goal. This does not produce `build/firered_sgb/src/sloopsvc.i` as claimed.
- **Evidence:** `Makefile` lines 226–227 style recipes are `@$(MAKE) GAME_VERSION=FIRERED GAME_REVISION=…` with no extra goals. `config.mk` sets `BUILD_NAME := firered` then `_sgb` only when `GAME_REVISION` is 101. `Makefile` line 49: `OBJ_DIR := $(BUILD_DIR)/$(BUILD_NAME)`. Line 304–312: `KEEP_TEMPS=1` writes `$(C_BUILDDIR)/$*.i` only while building that C object under the current `OBJ_DIR`.

### Finding
- **Location:** Plan Task 3 Step 6 and Task 6 Step 3 — `rg … && { echo FAIL; exit 1; }` checks on `sloopsvc.s` / `sloopsvc.i` / `sloopsvc.o`
- **Why it breaks / risks:** The success condition is “no matches.” `rg` exits 1 when it finds nothing, so `rg && { echo FAIL; exit 1; }` fails on a clean 101 `sloopsvc` artifact. An implementer following the plan literally cannot get a passing step without adding `|| true` (which the plan forbids) or changing the test.
- **Evidence:** Plan snippets such as `rg -n '\bsvc\b|\bswi\b' build/firered_sgb/src/sloopsvc.s && { echo 'FAIL: Sloop mnemonic in sloopsvc.s'; exit 1; }` and the same shape for `sloopsvc.i` / `objdump | rg`. After Task 2, `src/sloopsvc.c` is `#if IS_SWITCH_ROM` around the whole TU (`src/sloopsvc.c` line 7), so 101’s listing/object should contain no `svc`/`swi` — the no-match case is the intended pass.

### Finding
- **Location:** Plan Task 5 Step 2 (`src/link.c` LinkTest strip → `HAS_REV10_GBA_FIXES`)
- **Why it breaks / risks:** The strip is not one `#if` around `LinkTest_PrintHex` / `PrintNumChar` / `PrintChar` / `PrintString`. Those four names live in some blocks; other tester `#if`/`#else` pairs do not mention them. Promoting only the named printers omits their definitions on 101 while `Task_PrintTestData`’s `#else` still compiles and calls them. Promoting font data without `InitLinkTestBG` (or the reverse) also miscompiles. Leaving the unnamed blocks as `IS_SWITCH_ROM` keeps rev1 testers on 101, which contradicts `rev101.md` §7.6 / net keep-list item 4 (strip the unused testers).
- **Evidence:** Separate `#if REVISION >= 0xA` / `#else` regions in `src/link.c`: `gLinkTestBGInfo` (~92–96), `sLinkTestFontPal`/`sLinkTestFontGfx` (~179–183), `sASCIITestPrint` (~194–197), `InitLinkTestBG`/`LoadLinkTestBgGfx` (~268–304), `InitLinkTestBG(...)` call (~322–325), `LinkTest_PrintHex` calls (~435–448), `SetLinkDebugValues` use (~491–495), printer definitions (~1069–1126), `Task_PrintTestData` body (~1138–1163), `SetLinkDebugValues` definition (~1166–1173). Spec `rev101.md` §4 item 7.6 and §6 item 4 require the strip on 101.

### Finding
- **Location:** Plan verification commands using `make -j"$(nproc)"` (Task 2 Step 5, Task 3 Steps 5–6, Task 6 Steps 1–2)
- **Why it breaks / risks:** Those steps are written as required checks. `nproc` is not available on macOS. This tree’s own install docs say so, and the Makefile already special-cases Darwin. On macOS the command substitution fails (or yields an empty `-j`), so the compare/build gates as written do not run.
- **Evidence:** `INSTALL.md` lines 477–487: “`nproc` is not available on macOS. The alternative is `sysctl -n hw.ncpu`.” `Makefile` lines 38–40: `ifeq ($(shell uname -s),Darwin)` for `CPP`.
