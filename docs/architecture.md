# Architecture and build pipeline

## Repository layout

| Path | Responsibility |
|---|---|
| `FreeEnt/` | Main randomizer package, CLI commands, feature modules, data, scripts, and web server. |
| `FreeEnt/generator.py` | Build orchestrator and the `Environment` API used by randomizer modules. |
| `FreeEnt/*_rando.py` | Domain-specific randomization logic: characters, bosses, treasure, shops, objectives, and more. |
| `FreeEnt/scripts/` | F4C source that changes ROM events, data structures, text, and machine-code/data patches. |
| `FreeEnt/assets/db/` | CSV-like source databases consumed by Python randomizers. |
| `FreeEnt/binary_patches/` | Prebuilt binary payloads applied at known locations. |
| `f4c/` | FF4-specific compiler/decompiler toolkit. It parses F4C blocks and modifies the ROM. |
| `fetools/` | Specialized asset and rescripting tools. |
| `FreeEnt/server/` | Web generator application and generated/browser-side flag data. |

## Entry points

`python -m FreeEnt` enters `FreeEnt/__main__.py`. Its first positional argument is the clean ROM path, followed by a subcommand:

```bash
python -m FreeEnt /path/to/ff2us-v1.1-unheadered.smc make -h
python -m FreeEnt /path/to/ff2us-v1.1-unheadered.smc server --local
python -m FreeEnt /path/to/ff2us-v1.1-unheadered.smc rescript -h
```

The `make` command configures a `GeneratorOptions`, invokes `Generator.generate()`, then writes the ROM and diagnostics. The Python API is also usable directly:

```python
from FreeEnt import Generator

builder = Generator()
builder.options.seed = "architecture-example"
builder.options.flags.load("Kmain Cstandard Bstandard")
result = builder.generate("/path/to/clean.smc")

with open("example.smc", "wb") as output:
    output.write(result.rom)
print(result.verification)
```

Environment variables `FE_SALT`, `FE_SPOILER_SALT`, and `FE_EMBEDDED_REPORT_KEY` must be available where relevant. The checked-in `.env` mechanism is loaded by the CLI, but deployment secrets must never be committed.

## End-to-end build sequence

The central flow is `build()` in `FreeEnt/generator.py`:

1. **Validate and normalize flags.** Binary flag versions are checked and `FlagLogic.fix()` applies compatibility rules or reports invalid combinations.
2. **Create `Environment`.** Its deterministic numeric seed combines the textual seed, canonical flags, version, and the appropriate salt. Debug/test/hidden modes can intentionally affect reproducibility.
3. **Load baseline F4C.** Every path in `F4C_FILES` is loaded first. Later substitutions and compiler processing determine its final effect.
4. **Initialize shared state.** Built-in substitutions and embedded flag bytes are prepared. `wacky_rando.setup()` runs before the ordinary modules because it can affect their behavior.
5. **Run randomizer phases.** For each phase in `setup`, `apply`, `validate`, the generator calls that method on every module in `RANDO_MODULES` if it exists.
6. **Add cross-cutting scripts and assets.** Zeromus graphics, harp data, glitch fixes, quality-of-life patches, metadata, pregame text, and other global choices are appended.
7. **Preprocess scripts.** `ScriptPreprocessor` resolves `// %...%` conditionals and substitutions using flags, toggles, test settings, and `env.substitutions`.
8. **Compile.** `f4c.compile()` loads the clean ROM, parses all script blocks, applies structured edits and `BytesPatch` objects, postprocesses, and writes the resulting ROM.
9. **Package output.** The result includes the ROM bytes, canonical flags, verification icons, generated script, compiler report/symbols, and public/private spoiler logs.

### Why the three randomizer phases matter

The phases are global rather than per-module. In simplified form:

```python
for phase in ["setup", "apply", "validate"]:
    for module in RANDO_MODULES:
        getattr(module, phase, lambda env: None)(env)
```

This means all `setup()` functions finish before any `apply()` function runs, and all `apply()` functions finish before validation. Use them consistently:

- **`setup(env)`** establishes shared facts or requirements that downstream modules need: required objective characters, available slots, special challenge mode, and so on.
- **`apply(env)`** makes randomized decisions and emits ROM edits/spoilers.
- **`validate(env)`** checks the complete cross-module result. Raise a build error instead of allowing an unwinnable or internally inconsistent ROM.

Ordering inside `RANDO_MODULES` is also significant. If feature B consumes assignments produced by feature A, A must establish those values before B reads them in the same phase. Document such dependencies next to the module list when adding one.

## `Environment`: the feature integration surface

Randomizer modules receive one `Environment` instance. Its important surfaces are:

| API/state | Use |
|---|---|
| `env.options.flags` | Query canonical flags with `has`, `has_any`, `get_list`, and related methods. |
| `env.options.test_settings` | Force narrow scenarios for development; do not treat it as a user-facing feature API. |
| `env.rnd` | Main deterministic RNG. |
| `env.get_independent_rnd()` | Deterministic child RNG useful when isolating a feature's random-call stream. |
| `env.meta` | Shared cross-module facts. Establish keys in `setup` when possible. |
| `env.assignments` | Shared location/slot assignments. |
| `env.rewards` | Structured reward assignments. |
| `env.spoilers` | Public/private spoiler tables and raw sections. |
| `env.add_file(path)` | Load a repository F4C script once, relative to `FreeEnt/`. |
| `env.add_script(text)` | Append generated F4C source. |
| `env.add_substitution(key, value)` | Replace a preprocessor-delimited or inline placeholder. |
| `env.add_toggle(name)` | Enable a preprocessor toggle condition. |
| `env.add_binary(address, data, as_script=False)` | Apply bytes directly or render them as an F4C patch. |
| `env.add_pregame_text(...)` | Add a section to the generated in-ROM pregame information. |
| `env.blob` | Collect relocatable/data-blob content for features that use the blob system. |

### Choosing an edit mechanism

Use the highest-level mechanism that accurately represents the change:

1. **Structured F4C block** for known FF4 entities such as an event, text, monster, shop, actor, or formation.
2. **Generated F4C** when Python determines values but F4C can express the final edit clearly.
3. **Preprocessor substitution** when a mostly-static script needs a small generated region.
4. **`env.add_binary(..., as_script=True)`** for small explicit byte changes that should remain visible in the generated script.
5. **Raw `BytesPatch`/binary patch** for large opaque payloads or content that cannot be represented in F4C.

Visible, declarative F4C is generally easier to review, diagnose, rescript, and collision-check than opaque bytes.

## Determinism and random-call stability

The environment hashes seed, flags, version, and salt to seed `env.rnd`. As a result:

- Never use `random.choice`, `random.shuffle`, or the global random module in randomizer logic.
- Sort sets and dictionary-derived collections before randomly choosing from them. Python container iteration changes can otherwise change results.
- Understand that inserting a new `env.rnd` call changes all later choices using that RNG.
- Consider `env.get_independent_rnd()` for a feature whose future internal changes should not perturb the main stream. It still consumes one deterministic seed from the parent stream when created, so adding/removing the child RNG itself affects later behavior.
- Use a fixed seed and fixed flags during development to make regressions obvious.

Example:

```python
def apply(env):
    candidates = sorted(env.meta["available_characters"])
    feature_rnd = env.get_independent_rnd()
    selected = feature_rnd.choice(candidates)
    env.meta["example_selected_character"] = selected
```

## Flags and generated flag artifacts

`FreeEnt/flagspec.txt` is the source of truth for flag order, mutually exclusive groups, binary encoding, implicit behavior, slugs, and logic rules. Python code often queries a readable slug, while displayed flag strings use compact flag names.

After editing the spec, regenerate its derived outputs from the `FreeEnt` directory:

```bash
cd FreeEnt
python compile_flagspec.py
```

This updates at least the Python pickle and web source flag spec. Inspect all generated changes before committing. Changing flag order or binary encoding can break compatibility with existing binary flag strings, so treat it as a versioned format change rather than harmless reordering.

## F4C compiler architecture

`f4c.compile()` accepts the clean ROM, an output destination, any number of scripts/raw strings/`BytesPatch` objects, and compiler options. It:

- tokenizes code while removing comments;
- recognizes top-level blocks such as `event`, `text`, `trigger`, `formation`, `monster`, `shop`, `actor`, `patch`, `chr`, and `pal`;
- processes `consts` blocks first so later blocks can resolve symbolic constants;
- dispatches each block to a corresponding `compile_*` module;
- applies byte patches and postprocessing; and
- returns compiler metrics and symbols.

The checked-in `f4c/dump.*` files are valuable examples of the structured forms. Compiler grammars under `f4c/grammar*.lark` are the authoritative syntax when an example and implementation disagree.

## Output and diagnostic artifacts

A normal CLI build produces:

| Artifact | Purpose |
|---|---|
| `*.smc` | Generated playable ROM. Never commit it. |
| `*.smc.script` | Fully assembled/preprocessed F4C input embedded for rescripting. First stop for debugging. |
| `*.smc.symbols` | Symbol addresses emitted by the compiler, useful for debugging machine code and collisions. |
| `*.smc.spoiler.public` | Public spoiler information allowed by flags. |
| `*.smc.spoiler.private` | Complete private spoiler log. |
| `.lastseed` | Last generated seed, reused by `make --lastseed`. |
| `FreeEnt/.build/` | Compiler cache used by the CLI. Force rebuilding with `make --recompile`. |

## How the web and tools layers fit

The web generator ultimately configures and invokes the same generator concepts, but adds MongoDB, web assets, and patch distribution infrastructure. `fetools/` contains specialized asset import and rescripting utilities; it is not the primary seed-generation path. Keep core randomizer behavior in `FreeEnt/` so CLI and web builds remain aligned.
