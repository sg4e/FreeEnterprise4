# Adding features to the randomizer

This guide covers Python-side features: flags, random choices, assignments, databases, generated scripts, and spoiler output. For direct ROM scripting and machine-code/data patches, also read [Changing the SNES ROM](rom-modification-guide.md).

## Decide where the feature belongs

Prefer extending an existing module when the feature owns the same domain and lifecycle. For example, a treasure placement rule belongs in `treasure_rando.py`; a boss assignment constraint belongs in `boss_rando.py`. Create a new `*_rando.py` module when the feature has distinct state, meaningful setup/apply/validation work, or would make an existing module incoherent.

A feature can involve:

- a new user-visible flag;
- a Python decision or constraint;
- shared `env.meta`, rewards, or assignments;
- F4C source loaded conditionally;
- generated F4C or raw bytes;
- source database changes;
- spoiler and pregame documentation; and
- web-side/generated flag artifacts.

Write down those pieces before coding so that no integration step is missed.

## Lifecycle design

### `setup(env)`: establish requirements

Use `setup` for facts that other modules need while applying their own logic. Initialize all owned shared keys here, including empty sets/maps, so readers do not need defensive `get()` calls.

```python
def setup(env):
    env.meta["example_required_items"] = set()
    if env.options.flags.has("example_mode"):
        env.meta["example_required_items"].add("#item.Package")
```

### `apply(env)`: choose and emit

Use `apply` to choose deterministic content, update shared assignments, add spoiler entries, and emit ROM edits.

```python
from .spoilers import SpoilerRow


def apply(env):
    if not env.options.flags.has("example_mode"):
        return

    candidates = sorted(env.meta["available_characters"])
    if not candidates:
        raise ValueError("example mode has no available characters")

    selected = env.rnd.choice(candidates)
    env.meta["example_selected_character"] = selected
    env.add_substitution("example character", selected)
    env.add_file("scripts/example_feature.f4c")
    env.spoilers.add_table(
        "MISC",
        [SpoilerRow("Example character", selected, obscurable=True)],
        public=env.options.flags.has_any("-spoil:all", "-spoil:misc"),
    )
```

For production code, use the project's `BuildError` or domain-specific validation pattern where a configuration can fail; the simplified example uses `ValueError` only to emphasize the candidate check.

### `validate(env)`: assert the complete result

Use `validate` for cross-domain invariants that can only be assessed after every module applies:

```python
from .errors import BuildError


def validate(env):
    if not env.options.flags.has("example_mode"):
        return
    selected = env.meta.get("example_selected_character")
    if selected not in env.meta["available_characters"]:
        raise BuildError("Example mode selected an unavailable character")
```

Validation should explain how the build became invalid. Avoid silently repairing a serious invariant in `validate`; doing so can hide ordering bugs and change random-call behavior.

## Worked example: add a flag-controlled feature

Suppose a new `Xexample` flag should choose an available character, write that character's identifier into an existing ROM script, and publish a spoiler entry.

### 1. Add the flag specification

Edit `FreeEnt/flagspec.txt` in the appropriate `SPEC` group and add a unique slug such as `example_mode` in `SLUGS`. Add logic/implicit rules only if genuinely required. Keep mutually exclusive variants together.

Then regenerate derived artifacts:

```bash
cd FreeEnt
python compile_flagspec.py
cd ..
git diff -- FreeEnt/flagspec.txt FreeEnt/flagspec.pickle FreeEnt/server/srcdata/flagspec.js
```

**Compatibility warning:** changing order, grouping, or encoding affects binary flags. Append/organize changes according to the project's versioning policy; never casually reorder the spec for aesthetics.

### 2. Implement the Python decision

If the feature belongs in an existing domain module, add it there. Otherwise create `FreeEnt/example_rando.py` and import/add it to `RANDO_MODULES` in `FreeEnt/generator.py` at a position consistent with its dependencies.

```python
# FreeEnt/example_rando.py
from .errors import BuildError
from .spoilers import SpoilerRow


def setup(env):
    env.meta["example_character"] = None


def apply(env):
    if not env.options.flags.has("example_mode"):
        return

    candidates = sorted(env.meta["available_characters"])
    if not candidates:
        raise BuildError("Xexample requires at least one available character")

    chosen = env.rnd.choice(candidates)
    env.meta["example_character"] = chosen
    env.add_substitution("example character id", chosen)
    env.add_file("scripts/example_feature.f4c")
    env.spoilers.add_table(
        "MISC",
        [SpoilerRow("Example character", chosen, obscurable=True)],
        public=env.options.flags.has_any("-spoil:all", "-spoil:misc"),
    )


def validate(env):
    if env.options.flags.has("example_mode") and env.meta["example_character"] is None:
        raise BuildError("Xexample did not select a character")
```

The real representation may be a slug, constant, numeric actor ID, or assignment object. Convert it explicitly at the Python/F4C boundary rather than relying on accidental string forms.

### 3. Add the ROM-side script

```f4c
// FreeEnt/scripts/example_feature.f4c
patch($21F200 bus) {
    {% example character id:00 %}
}
```

An inline default (`:00`) makes the static script compilable when no substitution is supplied. If default behavior would be dangerous, omit the default so preprocessing fails loudly.

### 4. Build both branches

```bash
python -m FreeEnt "$ROM" make -s example-off -f 'Kmain Cstandard Bstandard' -o /tmp/example-off.smc -r
python -m FreeEnt "$ROM" make -s example-on  -f 'Kmain Cstandard Bstandard Xexample' -o /tmp/example-on.smc -r
rg -n "example_feature|21F200|Example character" /tmp/example-on.smc.*
```

Also build the same enabled seed twice and compare it byte-for-byte. Test combinations affecting `available_characters`.

## Randomness rules and examples

### Good: stable candidate order and environment RNG

```python
candidates = sorted(row.const for row in databases.get_items_dbview() if row.tier == 5)
chosen = env.rnd.choice(candidates)
```

### Bad: global RNG and unstable set order

```python
import random
chosen = random.choice(list(env.meta["available_characters"]))
```

### Weighted choice

Use existing utilities/patterns such as `Distribution` when appropriate rather than inventing incompatible weighting behavior. Confirm how zero/negative/empty weights behave before using them.

### Retry loops

Bound retry loops and provide a deterministic fallback or error. Unbounded rerolls can hang for some flag combinations:

```python
for _ in range(100):
    candidate = env.rnd.choice(candidates)
    if is_valid(candidate):
        break
else:
    raise BuildError("Unable to satisfy example placement constraints")
```

For complex assignments, constructive algorithms or the existing priority/requirement helpers are usually safer than repeated random guessing.

## Shared state and dependencies

`env.meta` is intentionally flexible but not self-documenting. Treat keys as an internal API:

- initialize owned keys in `setup`;
- use descriptive, feature-prefixed names where ambiguity is possible;
- document value shape near initialization;
- do not mutate another module's collection without understanding its contract;
- prefer existing structured reward/assignment classes over parallel dictionaries; and
- add validation around cross-module assumptions.

If a module needs another module's `apply()` result, its ordering in `RANDO_MODULES` matters. If it only needs declared requirements, move those requirements to `setup()` so all modules can see them before apply begins.

## Emitting ROM changes

### Load a static script

```python
if env.options.flags.has("example_mode"):
    env.add_file("scripts/example_feature.f4c")
```

`add_file` deduplicates paths case-insensitively. This is ideal for a reusable script with no or few generated values.

### Generate a structured block

```python
price = env.rnd.randrange(100, 1001, 10)
env.add_script(f"shop($01) {{ #item.Cure1 : {price} }}")
```

Use actual grammar supported by the corresponding F4C compiler; the shape above is illustrative. Consult existing scripts/dumps before emitting a block.

### Substitute a region in a static script

Python:

```python
env.add_substitution("example reward event", "give item #item.Package")
env.add_file("scripts/example_reward.f4c")
```

F4C:

```f4c
event($10) {
    // %example reward event%
    give item #item.Cure1
    // %end%
}
```

If the substitution exists, it replaces the delimited default body; otherwise the default body remains.

### Add explicit bytes

```python
from .address import BusAddress, UnheaderedAddress

env.add_binary(BusAddress(0x21F200), [0x01, 0x02], as_script=True)
env.add_binary(UnheaderedAddress(0x12345), [0xEA, 0xEA])
```

Prefer `as_script=True` for small changes because the generated script exposes the final patch. Use non-script binary patches when appropriate for opaque/large data.

## Extending source databases

Database definitions live in `FreeEnt/databases.py`, with source rows in `FreeEnt/assets/db/*.csvdb`. `csvdb.CsvDb` converts named columns according to a supplied type map; unknown columns remain strings.

To add a field:

1. Add the column to the relevant `.csvdb` header and every necessary row.
2. Add a converter in `databases.py` when the field is not a plain string (`int`, `HexInt`, `NullableHexInt`, or `List(...)`).
3. Consume it through a fresh database view.
4. Define behavior for blank/invalid values. The CSV coercion helper falls back to a type's default on conversion errors, which can conceal malformed source data, so validate important fields explicitly.

Example view use:

```python
items = databases.get_items_dbview()
high_tier = items.find_all(lambda item: item.tier >= 7 and item.price > 0)
chosen = env.rnd.choice(sorted(high_tier, key=lambda item: item.code))
```

Views can be refined without mutating the underlying database. Do not rely on incidental row order unless the file order is explicitly part of the feature.

## Spoiler design

Every hidden random choice that affects routing, progression, or debugging should appear in the private spoiler. Public visibility should follow existing `-spoil:*` conventions.

```python
env.spoilers.add_table(
    "MISC",
    [SpoilerRow("Example result", result_name, obscurable=True)],
    public=env.options.flags.has_any("-spoil:all", "-spoil:misc"),
)
```

- Use `obscurable=True` for values that spoiler sparsification may hide.
- Mark internal-only sections `public=False`.
- Keep headings consistent so related rows merge into an existing table.
- Include enough context to diagnose an invalid seed without reading raw bytes.

## Feature completion checklist

- [ ] Flag source and generated artifacts updated, if applicable.
- [ ] Module added in the correct phase/order, if applicable.
- [ ] Stable deterministic RNG usage.
- [ ] Candidate pools and cross-module invariants validated.
- [ ] Static/generated F4C or bytes use explicit, collision-checked addresses.
- [ ] Private and properly gated public spoiler output.
- [ ] Disabled, enabled, repeatability, boundary, and relevant combination builds.
- [ ] Gameplay verification of the affected path.
- [ ] No ROMs, outputs, caches, or secrets committed.
