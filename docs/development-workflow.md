# Development workflow

## Prerequisites and setup

The historical minimum in the project README is Python 3.7. For maintenance work, use a Python version that is compatible with the pinned/unpinned dependencies in your environment and verify it by building a seed. You also need a legally obtained, **headerless FF2 US v1.1 ROM**.

```bash
git clone <repository-url>
cd FreeEnterprise4
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
```

The package must be importable from the repository root. Running from the root normally puts it on `sys.path`; the original setup also recommends placing a `fe.pth` file containing the repository root in the virtual environment's `site-packages` directory.

Configure local-only values in the environment or an uncommitted `.env`:

```dotenv
FE_SALT=local-development-salt
FE_SPOILER_SALT=local-spoiler-salt
# AES key length must be valid for pyaes in the paths that embed/extract reports.
FE_EMBEDDED_REPORT_KEY=replace-with-a-valid-local-key
```

Do not reuse production secrets or commit local secrets. The web generator additionally requires MongoDB and a platform-appropriate Floating IPS executable, as described in the root README.

## Establish a repeatable baseline

Use one clean source ROM, one fixed seed, and explicit flags. Record a checksum of the source ROM locally so you do not accidentally switch revisions or use a headered copy.

```bash
sha256sum /absolute/path/to/clean-unheadered.smc
python -m FreeEnt /absolute/path/to/clean-unheadered.smc make \
  --seed docs-baseline \
  --flags 'Kmain Cstandard Bstandard' \
  --output /tmp/fe-baseline.smc \
  --metrics \
  --recompile
```

Useful CLI options:

- `--seed`: fixed textual seed.
- `--flags`: textual or binary flag set accepted by `FlagSet.load()`.
- `--output`: explicit output path; strongly recommended during development.
- `--metrics`: print compiler timing and verification icons.
- `--recompile`: bypass cached compilation.
- `--lastseed`: reuse `.lastseed`.
- `--test`: load JSON from a file, parse JSON text, or parse semicolon-delimited test settings. This is useful for forcing narrow branches, but test-setting builds are not a substitute for normal flag combinations.
- `--spoileronly`: generate spoilers without a playable output ROM where supported by the build path.

## Inspecting a build

### Read the generated script

The generated `.script` is the exact post-preprocessor source sent through the final build flow and embedded for rescripting. Search it when a substitution did not happen, a flag branch is wrong, or an expected patch is absent:

```bash
rg -n "my feature|\$21F000|event\(" /tmp/fe-baseline.smc.script
```

### Read symbols

Use the `.symbols` file to map labels to addresses when debugging in an emulator or examining a generated patch:

```bash
rg -n "Rando_|MyFeature" /tmp/fe-baseline.smc.symbols
```

### Compare outputs carefully

A byte diff tells you that output changed, not whether it changed correctly:

```bash
cmp -l /tmp/fe-before.smc /tmp/fe-after.smc | head -100
sha256sum /tmp/fe-before.smc /tmp/fe-after.smc
```

Also compare scripts and spoilers. Python-only changes may alter choices across many addresses because deterministic random-call order changed.

```bash
diff -u /tmp/fe-before.smc.script /tmp/fe-after.smc.script
diff -u /tmp/fe-before.smc.spoiler.private /tmp/fe-after.smc.spoiler.private
```

## Validation matrix for a feature

At minimum, validate:

1. **Feature disabled:** output remains valid and feature code/data is absent or inert.
2. **Feature enabled:** intended behavior appears.
3. **Same seed twice:** repeated builds with identical source ROM, environment, version, seed, flags, and options are identical.
4. **Relevant combinations:** every flag or randomizer that shares assignments, addresses, events, or scripts with the feature.
5. **Boundary cases:** empty candidate lists, one candidate, maximum counts, long text, maximum byte values, and bank boundaries.
6. **Gameplay:** boot, start/load a game, exercise the changed event/mechanic, save/reset if relevant, and complete any affected progression path.
7. **Spoilers and metadata:** public information respects spoiler flags; private output identifies the chosen result.

Example repeatability check:

```bash
python -m FreeEnt "$ROM" make -s repeatable -f "$FLAGS" -o /tmp/a.smc -r
python -m FreeEnt "$ROM" make -s repeatable -f "$FLAGS" -o /tmp/b.smc -r
cmp /tmp/a.smc /tmp/b.smc
cmp /tmp/a.smc.script /tmp/b.smc.script
cmp /tmp/a.smc.spoiler.private /tmp/b.smc.spoiler.private
```

## Debugging strategy

### A Python build fails

- Read the full traceback; identify which phase and module ran.
- Check that required `env.meta` keys are established in `setup()` before use.
- Check candidate pools before `choice`, `sample`, or assignment logic.
- Use sorted collections and `env.rnd`.
- Raise `BuildError` with actionable context when a user-facing flag combination cannot work.

### Preprocessing fails or emits the wrong branch

- Search the source script and generated `.script` for the delimiter.
- Confirm whether the condition checks `flags:`, `test:`, or a bare toggle name.
- Check that an exact substitution key matches, including spaces and capitalization.
- Remember that an unmatched ordinary substitution delimiter preserves its default body; an unmatched inline substitution without a default raises `BuildError`.

### F4C compilation fails

- Reduce the problem to a single generated block when possible.
- Compare with similar checked-in scripts and `f4c/dump.*` examples.
- Inspect the corresponding `f4c/grammar_*.lark` and `f4c/compile_*.py` implementation.
- Verify constant family/name spelling and parameter address form.
- Rebuild with `--recompile` to eliminate stale cache effects.

### The ROM builds but crashes or corrupts data

- Confirm address space and header status.
- Search the entire repository and generated script for overlapping addresses.
- Check instruction width, processor flags, bank assumptions, return convention, and overwritten instruction boundaries for machine-code patches.
- Check table record length and index arithmetic for data patches.
- Use emulator breakpoints/watchpoints and generated symbols.
- Re-test from a clean save; save data may retain old structures or configuration.

## Code review checklist

- Is the feature's source of truth clear: Python, F4C, database, or binary asset?
- Does it use the highest-level safe edit mechanism?
- Are all random choices deterministic and based on stable ordering?
- Does module phase/order match its dependencies?
- Are shared metadata keys named clearly and initialized early?
- Are invalid candidate pools/flag combinations validated?
- Does the feature add useful private/public spoiler information?
- Are address choices documented and collision-checked?
- Are generated artifacts regenerated from their sources?
- Were disabled/enabled/repeatable/combination/gameplay cases checked?
- Are ROMs, generated outputs, cache files, and secrets excluded from the commit?
