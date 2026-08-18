# Round findings (raw)

Reviewer model: Grok 4.6 Fast. Isolated. No severity assigned by the reviewer.

### Finding
- **Location:** Plan Task 3 Step 6, preferred and third “prove no Sloop” commands (`make … GAME_REVISION=101 KEEP_TEMPS=1` then `test` on `build/firered_sgb/src/sloopsvc.s` / `sloopsvc.i`)
- **Why it breaks / risks:** Those listings are only written when the C recipe actually runs. Task 3 Step 5 already builds `pokefirered_sgb.gba` with default `KEEP_TEMPS=0`, so `build/firered_sgb/src/sloopsvc.o` is newer than `src/sloopsvc.c`. A later `KEEP_TEMPS=1` make does not rebuild that object, never creates `.s`/`.i`, and the `test ! -f …sloopsvc.s` / `test -f …sloopsvc.i` checks fail on a correct ROM. The plan presents this as the preferred proof that 101 has no Sloop body.
- **Evidence:** `config.mk` has `KEEP_TEMPS ?= 0`. `Makefile` 304–312: `ifneq ($(KEEP_TEMPS),1)` pipes cc1 to `as` and does not write `$*.s`/`$*.i`; the `KEEP_TEMPS=1` branch is the only one that writes `$(C_BUILDDIR)/$*.i` and `$*.s`. Rebuilds are timestamp-based on `$(C_SUBDIR)/%.c` → `$(C_BUILDDIR)/%.o`. Changing `KEEP_TEMPS` does not invalidate an existing `.o`. `OBJ_DIR` is `build/$(BUILD_NAME)` (`Makefile` 48–49, 63), so Step 5 and Step 6 share `build/firered_sgb/src/sloopsvc.o`.

### Finding
- **Location:** Plan Task 6 Step 4 leftover-guard check: `rg 'REVISION\s*(>=|<)\s*0xA' --glob '*.{c,h}'` empty
- **Why it breaks / risks:** Assembler still sees `REVISION` via `--defsym REVISION=$(GAME_REVISION)` (`Makefile` 72). For `GAME_REVISION=101`, `.if REVISION >= 0xA` is true (101 > 10), so 101 would compile Switch explosion blend duration `5` instead of rev1 `8`. Spec drops that cosmetic. Task 2 Step 3 does convert `data/battle_anim_scripts.s` to `.if REVISION == 10`, but the final checklist never greps `*.s`. A missed or reverted asm conversion would ship on 101 while Task 6 still reports no leftover `>= 0xA`.
- **Evidence:** `data/battle_anim_scripts.s` 1667–1671 (`Move_EXPLOSION`: `.if REVISION >= 0xA` → duration `5`, `.else` → `8`). That is the only `REVISION >= 0xA` in `*.s` on disk. `rev101.md` §8 drop table: `Move_EXPLOSION` blend duration `8 → 5` stays Switch. Task 6 Step 4 glob is `*.{c,h}` only; Task 2 Step 4 is the only step that greps `*.s`.
