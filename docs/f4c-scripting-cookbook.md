# F4C scripting cookbook

This cookbook is an example-heavy introduction to writing F4C scripts for Free Enterprise. It focuses on the day-to-day task of changing FF4 content: finding a target, expressing the change with a structured block, integrating generated values, compiling it into a seed, and diagnosing mistakes.

For the compiler and preprocessor concepts behind these examples, read [F4C and script preprocessor reference](f4c-and-preprocessor.md). For raw addressing and machine-code safety, read [Changing behavior in the SNES ROM](rom-modification-guide.md).

> **Important:** examples that name existing records are representative of syntax used by this repository. Before applying one, verify the target record, constants, available space, and behavior for the exact feature you are changing. A script can be syntactically valid while still producing broken gameplay.

## 1. The basic workflow

A productive F4C workflow is:

1. Identify the entity or address to change.
2. Find its current representation in `f4c/dump.*`, `FreeEnt/scripts/`, or the generated seed `.script`.
3. Copy the smallest relevant block into a focused script.
4. Change only the fields needed by the feature.
5. Load the script from `FreeEnt/generator.py` or a randomizer module.
6. Generate with a fixed seed and `--recompile`.
7. Inspect the generated `.script`, `.symbols`, and spoiler output.
8. Test the changed behavior in an emulator.

Useful searches:

```bash
# Find every source definition/reference for an event.
rg -n "event\(\$45\)|#DefeatedAntlion" FreeEnt/scripts f4c

# Find a structured record in the vanilla dumps.
rg -n "^shop\(\$00\)|^formation\(\$00\)" f4c/dump.*

# Find all direct patches touching a bus-address region.
rg -n "21f2|\$21F2" FreeEnt f4c

# Inspect what a particular generated seed actually compiled.
rg -n "event\(\$45\)|patch\(\$21F2" /tmp/example.smc.script
```

## 2. How a script reaches the compiler

### Always load a static script

Add a path to `F4C_FILES` in `FreeEnt/generator.py` when every build must include the script:

```python
F4C_FILES = """
    scripts/default.consts
    scripts/my_always_on_change.f4c
"""
```

Keep always-on scripts focused. Their blocks participate in every flag combination and can overwrite blocks from other source files.

### Load a script conditionally

For a feature controlled by Python logic or a flag, load it from a randomizer module:

```python
def apply(env):
    if env.options.flags.has("example_mode"):
        env.add_file("scripts/example_mode.f4c")
```

`env.add_file()` resolves paths relative to `FreeEnt/` and deduplicates files case-insensitively.

### Generate an entire block from Python

Use `env.add_script()` for compact generated content:

```python
def apply(env):
    chosen = env.rnd.randrange(0x100)
    env.add_script(f"patch ($21F200 bus) {{ {chosen:02X} }}")
```

Prefer a static script plus substitutions when the generated block becomes long; static scripts are easier to read and syntax-highlight.

### Compile a scratch script directly with the Python API

For isolated experiments, call F4C without running the randomizer:

```python
import f4c

options = f4c.CompileOptions()
options.force_recompile = True

f4c.compile(
    "/path/to/clean-unheadered.smc",
    "/tmp/scratch-output.smc",
    "/tmp/scratch.f4c",
    options=options,
)
```

Direct compilation does **not** automatically provide all constants, extensions, relocations, and baseline scripts loaded by a normal Free Enterprise build. If a scratch script references project-defined constants or routines, compile it through the normal generator or explicitly include the required source files.

## 3. Anatomy of an F4C file

Most source is a series of top-level blocks:

```f4c
// A line comment

/* A multi-line
   comment */

consts(example) {
    $00 Disabled
    $01 Enabled
}

patch($21F200 bus) {
    01 02 03 04
}
```

The compiler processes `consts` blocks before other block types. Other blocks are generally processed in source order after all constants are known. When two scripts redefine the same structured entity or write the same bytes, the later effect may replace or overlap the earlier effect; do not depend on accidental ordering without documenting it.

### Numeric and symbolic values

Common forms include:

```f4c
$2A                 // hexadecimal value
42                  // decimal value, where the grammar allows it
#item.Package       // family-qualified project constant
#Package            // shorthand accepted where the active constant context resolves it
```

The exact accepted value forms depend on the block grammar. If a symbolic name fails, inspect the relevant constants file and compiler grammar rather than replacing it immediately with an unexplained number.

## 4. Constants cookbook

### Define a constant family

```f4c
consts(example_mode) {
    $00 Off
    $01 On
    $7F Debug
}
```

A `consts` body is made of value/name pairs. Names must be identifiers; values are decimal or `$`-prefixed hexadecimal.

### Define local placement names inside an event

Events commonly define a local `placement` family so movement commands remain readable:

```f4c
event($45) {
    consts(placement) {
        0 PartyLeader
        1 ChildRydia
        2 AntlionLeftClaw
        3 AntlionRightClaw
    }

    p #PartyLeader move up
    p #ChildRydia face down
}
```

Local symbolic names are much safer than scattering numeric placement indexes through an event.

### Emit constant bytes in a patch

A patch can resolve constants. Each leading `#` emits one low-order byte:

```f4c
consts(example) {
    $123456 LongValue
}

patch($21F200 bus) {
    #example.LongValue       // 56
    ##example.LongValue      // 56 34
    ###example.LongValue     // 56 34 12
}
```

Use this for pointers and table entries only after confirming required byte width and endianness.

## 5. Patch cookbook

A `patch` block writes bytes directly. This is the lowest-level common F4C block and should be used deliberately.

### Patch by headerless file offset

```f4c
patch($07FD7) {
    0B
}
```

An address without `bus` is treated as a ROM/file address by the patch grammar. Free Enterprise expects an unheadered source ROM.

### Patch by SNES bus address

```f4c
patch($03A0B2 bus) {
    80
}
```

Marking the address `bus` makes the CPU-visible address explicit. Prefer this form when documenting a runtime routine or hook.

### Multi-line data patch

```f4c
patch($21F200 bus) {
    00 01 02 03 04 05 06 07
    08 09 0A 0B 0C 0D 0E 0F
}
```

Whitespace is ignored between byte strings. Comments can explain fields, but keep comments outside ambiguous byte runs.

### Python-generated visible patch

```python
from .address import BusAddress

payload = [0x00, 0x01, 0x02, 0x03]
env.add_binary(BusAddress(0x21F200), payload, as_script=True)
```

This creates a patch block in the generated seed `.script`, which is easier to audit than an invisible raw patch.

### Patch checklist

Before adding a patch, answer all of these:

- Is the address a bus address or headerless file offset?
- What currently occupies every overwritten byte?
- Does the patch replace complete machine instructions or complete table fields?
- Does another script write the same range?
- Can a flag combination relocate or rewrite the target?
- Is the payload allowed to cross a bank boundary?
- How will the behavior be tested in-game?

## 6. Text cookbook

### Replace a message using an F4C text block

```f4c
text(bank 1 message $A0) {
    Package opened
    automatically__
}
```

The target determines available storage and runtime context. Verify line wrapping and control codes in-game.

### Replace text with F4T format

F4T files use named section headers and are useful for large text collections:

```text
--- bank 1 message $05 ---
Locked.

--- bank 1 message $06 ---
Opened!
```

A file with the `.f4t` extension is parsed as text input. Raw input can also be autodetected as text when formatted appropriately.

### Use text control codes

Existing text dumps demonstrate bracketed control codes:

```text
Found [item]!
Good night![pause 5][next]
[Cecil]:Where are we?
```

Do not invent control codes. Find an existing use or inspect the text encoding implementation before relying on one.

### Generate encoded text bytes in Python

```python
import f4c
from .address import BusAddress

encoded = f4c.encode_text("Example")
env.add_binary(BusAddress(0x21F200), encoded, as_script=True)
```

`f4c.encode_text()` returns FF4-encoded bytes, not ASCII, and removes a trailing terminator from the encoded result. Add termination/padding only when the destination format requires it.

## 7. Event scripting cookbook

Events are sequences of commands that manipulate maps, actors, flags, music, messages, battles, and progression state. Existing scripts are the best command reference because the event grammar is broad.

### Show a message and set a progression flag

```f4c
event($70) {
    message $05
    set #ExampleComplete
}
```

Before claiming an event ID or flag, verify it is appropriate for the project. Randomizer scripts often repurpose vanilla entities intentionally.

### Give an item with feedback

```f4c
event($70) {
    sound #GetItem
    message $06
    give item #Package
    set #ExampleComplete
}
```

A real reward event may also need inventory-capacity handling, objectives, dynamic reward-slot delivery, and spoiler integration. Prefer existing randomizer reward routines when implementing randomized rewards.

### Move the player and an NPC

```f4c
event($70) {
    consts(placement) {
        0 ExampleNpc
    }

    player face up
    player move up
    p #ExampleNpc face left
    p #ExampleNpc move right
}
```

The local placement number must match the map's placement index. Movement can softlock if the destination tile, NPC tangibility, or event trigger layout is wrong.

### Run movements simultaneously with `batch`

```f4c
event($70) {
    consts(placement) {
        0 ExampleNpc
    }

    batch 2 {
        player move up
        p #ExampleNpc move left
    }
}
```

Use an existing event with the desired timing as a model. Batch semantics and timing affect choreography and collision behavior.

### Load a map and restore music

```f4c
event($70) {
    load map #FieldOutsideMist at 15 14 facing down
    music #Overworld
}
```

Map transitions may also require vehicle preservation, NPC activation state, palette/tint cleanup, party visibility, and progression flags. Copying only `load map` from a complex transition can leave stale state behind.

### Start a battle and record completion

```f4c
event($70) {
    music #None
    fight $98
    set #ExampleBattleComplete
    music #Feymarch
}
```

Free Enterprise boss battles often go through randomizer-specific extension routines instead of directly using `fight`. Follow an existing randomized boss event when the battle participates in boss assignment, objectives, or reward delivery.

### Call an event-extension routine

Free Enterprise scripts use bracket syntax for extended commands/routines:

```f4c
event($70) {
    [#B #Objectives_Tick #objective.quest_antlionnest]
}
```

Only call a routine after reading its implementation and existing call sites. Confirm argument width/order, required state, and whether it preserves the event interpreter context.

### Use a cancel label

Some commands branch to the special `cancel:` label when the player declines:

```f4c
event($70) {
    confirm message $11B
    message $06
cancel:
    message $05
}
```

Verify the command's actual cancellation behavior in the grammar/compiler and test both choices.

### Event review checklist

- Which map and placement indexes are assumed?
- Which flags prevent the event from repeating?
- What happens on re-entry after completion?
- Are the player, party, NPCs, screen, tint, music, and vehicles left in valid states?
- Does the event deliver randomized rewards through the correct routine?
- Does it tick relevant objective progress?
- Can inventory-full, party-full, or battle-loss cases break it?
- Does save/load during nearby gameplay preserve correct behavior?

## 8. Event-call cookbook

An `eventcall` selects an event based on progression flags. It is often attached to an NPC or map interaction.

### Always call one event

```f4c
eventcall($01) {
    $0B
}
```

### Choose by flag state

```f4c
eventcall($03) {
    if #CecilBecamePaladin, not #DefeatedBaigan:
        $1A
    else:
        $00
}
```

Conditions on one `if` line are combined. Use `not` for an unset flag. Preserve an appropriate fallback; event `$00` is commonly used for no event in vanilla data.

### Multiple prioritized conditions

```f4c
eventcall($08) {
    if not #LearnedOdin, #EnteredFeymarch:
        $19
    if not #FindingOdinBeforeFeymarch:
        $18
    else:
        $00
}
```

Ordering is significant. Test every reachable flag combination, especially combinations that satisfy more than one condition.

## 9. Trigger cookbook

Triggers place treasure, teleports, and other interactions on maps.

### Treasure trigger

```f4c
trigger(#BaronTown 0) {
    position 8 2
    treasure #Heal
}
```

Randomized treasure is normally emitted through the treasure randomizer rather than hardcoded into a standalone script. Preserve chest flags and assignment semantics.

### Teleport trigger

```f4c
trigger(#BaronTown 7) {
    position 20 26
    teleport #BaronInn at 14 17 facing up
}
```

Test both directions of a transition. Confirm the destination is walkable and does not immediately retrigger another teleport unexpectedly.

### Event trigger

Use the exact syntax demonstrated by an existing trigger/dump for the relevant trigger kind. Trigger records are compact and target-specific; do not assume treasure and event triggers have interchangeable fields.

## 10. NPC and placement cookbook

An NPC record describes reusable NPC behavior/appearance, while a placement puts an NPC instance on a map.

### Override an NPC sprite conditionally through substitution

```f4c
npc(#AntlionLeftClaw) {
    sprite
        // %antlion_slot sprite left%
        #AntlionClawLeft
        // %end%
}
```

If Python provides `antlion_slot sprite left`, that body replaces the default sprite. Otherwise the vanilla/default symbol remains.

### Place an NPC on a map

```f4c
placement($79 0) {
    npc #fe_PartyLeader
    position 14 22
    face down
}
```

A placement can also control walking, tangibility, palette, turning, marching, and speed:

```f4c
placement($00 5) {
    npc #BaronToroiaWoman
    position 16 18
    walking on
    tangible
    face up
    palette 0
    turning on
    marching on
    speed 1
}
```

Replacing an entire placement can discard fields supplied by a prior script. When you only need a small conditional fragment, use a focused block patterned after existing partial overrides and verify compiler merge behavior.

## 11. Shop cookbook

A shop block lists its inventory:

```f4c
shop($00) {
    #Rod
    #Staff
    #ShortBow
    #IronArrow
}
```

To generate a shop from Python:

```python
items = ["#item.Rod", "#item.Staff", "#item.ShortBow"]
body = "\n    ".join(items)
env.add_script(f"shop($00) {{\n    {body}\n}}")
```

Use the constant form expected by the compiler's active constants. Enforce shop capacity, duplicates, progression restrictions, price behavior, Japanese/US manifest differences, and spoiler rules in Python before emitting the block.

## 12. Monster, formation, drop, and AI cookbook

### Define a formation

```f4c
formation($00) {
    monsters {
        $00 x 3
    }
    arrangement $00
    gfx bits 2
    cursor graph $01
}
```

Formation layout, graphics bits, monster slots, floating state, battle flags, and cursor graph must agree. A formation that compiles can still draw incorrectly or crash.

### Define a drop table

```f4c
droptable($00) {
    common #Cure1
    uncommon #Cure1
    rare #Cure1
    mythic #Cure1
}
```

A monster must reference the intended drop table and drop probability for this to matter. Test all regional drop-rule scripts that may replace behavior.

### Define a simple AI script

```f4c
ai_script($01) {
    fight
}
```

More involved scripts can target and use spells/commands:

```f4c
ai_script($09) {
    target random monster
    use #Ice2
}
```

AI has separate condition data and action scripts. Consult `f4c/dump.ai.f4c`, `f4c/dump.aiscripts.f4c`, `grammar_ai.lark`, and existing boss scripts before adding reactions or phases.

### Monster editing strategy

Monster blocks contain many coupled fields: stats, status/element properties, graphics, AI, drops, races, and flags. Start by copying the full relevant monster from `f4c/dump.monsters.f4c`, then change one field at a time. Test normal attacks, spells, status effects, defeat, and every formation that uses the monster.

## 13. Actor and spell-set cookbook

### Define actor equipment and commands

```f4c
actor(#DKCecil) {
    name $00
    load from stats $00
    discard
    commands {
        #Fight
        #Item
    }
    right hand #ShadowSword
    left hand #ShadowShield
    head #ShadowHelm
    body #ShadowArmor
    arms #ShadowGauntlet
}
```

Actor records interact with character randomization, starting equipment, command availability, saved actor slots, and party assembly. Avoid replacing actor records casually in a randomized build.

### Define learned spells

```f4c
spellset(#PCecil) {
    initial {
        #Cure1
    }
    learned {
        3  #Sight
        8  #Peep
        15 #Cure2
    }
}
```

Check spell-set capacity, duplicate spells, level boundaries, character variants, and randomizer features that rewrite learned spells.

## 14. Map and map-grid cookbook

### Change one map tile

```f4c
mapgrid($4C 17 5) {
    01
}
```

This writes a tile at map-grid coordinates. Verify the correct map-grid ID, layer/encoding, passability implications, and visual neighbors.

### Use run-length-like map-grid syntax from existing scripts

Some map-grid blocks use compact syntax such as:

```f4c
mapgrid($172 15 0) {
    66 \ 3B
}
```

Do not infer the meaning of compact operators from appearance. Read `grammar_map.lark` and `compile_map.py`, then compare output against the original map grid.

### Replace map metadata

Map metadata has many fields governing battle backgrounds, tilesets, exits, NPCs, music, and more. Copy a full record from `f4c/dump.mapinfo.f4c` and make a minimal change. Always test entrances, exits, menus, encounters, and re-entry.

## 15. Preprocessor recipe collection

The Free Enterprise preprocessor runs before F4C. It is line-oriented and intentionally simple; do not nest regions.

### Flag-controlled block

```f4c
// %if flags:example_mode%
patch($21F200 bus) { 01 }
// %else%
patch($21F200 bus) { 00 }
// %end%
```

### Require one flag and forbid another

```f4c
// %if flags:example_mode ~vintage%
patch($21F200 bus) { 01 }
// %end%
```

### Toggle-controlled block

Python:

```python
env.add_toggle("example_internal_hook")
```

F4C:

```f4c
// %if example_internal_hook%
patch($21F200 bus) { 01 }
// %end%
```

Bare conditions are toggle names. They do not use a `toggle:` prefix.

### Developer test-setting block

```f4c
// %if test:example_case%
patch($21F200 bus) { FF }
// %end%
```

Test settings are for forcing development scenarios, not stable player-facing configuration.

### Replace a default region

Python:

```python
env.add_substitution("example event body", "give item #Package")
```

F4C:

```f4c
event($70) {
    // %example event body%
    give item #Cure1
    // %end%
}
```

When the key exists, the generated value replaces the default region. When absent, the default remains.

### Inline substitution with a required value

Python:

```python
env.add_substitution("example byte", "7F")
```

F4C:

```f4c
patch($21F200 bus) { {% example byte %} }
```

If Python does not provide the value, preprocessing fails. This is desirable when silently using a default would corrupt behavior.

### Inline substitution with a safe default

```f4c
patch($21F200 bus) { {% example byte:00 %} }
```

Use defaults only when they represent an intentionally valid disabled/fallback state.

### Generate a byte sequence substitution

```python
values = [0x01, 0x02, 0xA0, 0xFF]
env.add_substitution("example table", " ".join(f"{value:02X}" for value in values))
```

```f4c
patch($21F200 bus) {
    {% example table %}
}
```

Validate table size in Python before emitting it:

```python
EXPECTED_SIZE = 4
if len(values) != EXPECTED_SIZE:
    raise BuildError(f"Example table must contain {EXPECTED_SIZE} bytes")
```

## 16. End-to-end feature examples

### Example A: flag-controlled static patch

Python module:

```python
def apply(env):
    if env.options.flags.has("example_mode"):
        env.add_file("scripts/example_mode.f4c")
```

Script:

```f4c
// FreeEnt/scripts/example_mode.f4c
patch($21F200 bus) {
    01
}
```

Use this pattern when the enabled behavior is static and the disabled behavior requires no edit.

### Example B: choose a value and substitute it into a script

Python module:

```python
from .errors import BuildError


def apply(env):
    if not env.options.flags.has("example_mode"):
        return

    candidates = sorted(env.meta["available_characters"])
    if not candidates:
        raise BuildError("Example mode has no available characters")

    chosen = env.rnd.choice(candidates)
    actor_id = CHARACTER_ACTOR_IDS[chosen]
    env.add_substitution("example actor id", f"{actor_id:02X}")
    env.add_file("scripts/example_actor.f4c")
```

Script:

```f4c
patch($21F200 bus) {
    {% example actor id %}
}
```

Use stable candidate ordering, `env.rnd`, explicit conversion to the ROM representation, and a required inline substitution.

### Example C: generate a complete shop block

```python
def apply(env):
    if not env.options.flags.has("example_shop"):
        return

    candidates = sorted(["#Cure1", "#Heal", "#Life", "#Tent"])
    selected = env.rnd.sample(candidates, 3)
    body = "\n    ".join(selected)
    env.add_script(f"shop($00) {{\n    {body}\n}}")
```

For production, also add spoiler output and validate the progression/economy constraints relevant to the target shop.

### Example D: conditional default event body

Python:

```python
def apply(env):
    if env.options.flags.has("example_reward"):
        env.add_substitution(
            "example reward delivery",
            "sound #GetItem\n    give item #Package",
        )
```

F4C:

```f4c
event($70) {
    // %example reward delivery%
    sound #GetItem
    give item #Cure1
    // %end%
    set #ExampleComplete
}
```

The completion flag remains outside the substitution so both paths preserve the event's progression invariant.

### Example E: explicit little-endian table record from Python

```python
from .address import UnheaderedAddress

TABLE_BASE = 0x12345
RECORD_SIZE = 4
INDEX = 7
VALUE = 0x3456

record_address = TABLE_BASE + INDEX * RECORD_SIZE
payload = [VALUE & 0xFF, (VALUE >> 8) & 0xFF]
env.add_binary(UnheaderedAddress(record_address), payload, as_script=True)
```

This example deliberately names base, size, index, value, byte order, and address space. A real implementation should validate index bounds and document the remaining record fields.

## 17. Troubleshooting cookbook

### “No compiler found for block type …”

The top-level block name is not registered in `f4c/compile.py`. Check spelling and whether the desired construct belongs inside another block. Unknown top-level types are reported and skipped, so treat this message as a failed build even if output is produced.

### “Expected block type identifier” or brace errors

Check for:

- an unmatched `{` or `}`;
- text accidentally placed outside a block;
- malformed block parameters;
- a preprocessor substitution that emitted incomplete syntax; or
- braces inside a generated string.

Inspect the final generated `.script`, not only the static source.

### An inline substitution has no value

Either provide the exact key in Python:

```python
env.add_substitution("example byte", "00")
```

or add an intentional safe default:

```f4c
{% example byte:00 %}
```

Check spaces and capitalization; substitution names are exact after trimming surrounding whitespace.

### A conditional selected the wrong branch

- Confirm Python queries and F4C conditions use the flag **slug**, not necessarily its displayed compact spelling.
- Confirm bare conditions are toggles and `test:` conditions are test settings.
- Confirm every opening directive has one `%end%`.
- Avoid nested preprocessor regions.
- Search the generated `.script` to see the actual selected branch.

### A structured block compiles but does nothing

- Verify the edited entity is actually used by the reachable game path.
- Check whether a later script redefines it.
- Check whether the randomizer redirects the event, reward, boss, formation, or shop elsewhere.
- Search the generated script for multiple definitions.
- Test from a clean/new save when saved state can retain the old behavior.

### A ROM crashes after a patch

- Confirm headerless offset versus bus address.
- Confirm the patch did not cross a bank or record boundary.
- Confirm code patches replace complete instructions.
- Confirm accumulator/index widths and return instruction for 65816 code.
- Search for overlapping patches.
- Use an emulator debugger and generated symbols to identify the failing access.

## 18. F4C scripting review checklist

- [ ] The target entity/address was found in dumps, source, or a generated script.
- [ ] The highest-level suitable structured block is used.
- [ ] Constants explain values wherever the grammar permits.
- [ ] The script is focused and loaded only when needed.
- [ ] Generated values use stable deterministic randomizer logic.
- [ ] Substitution keys match exactly and defaults are intentionally safe.
- [ ] Event progression flags, rewards, objectives, and re-entry behavior are preserved.
- [ ] Direct patches document address space, overwritten bytes, and ownership.
- [ ] The final generated `.script` contains the expected block exactly once unless multiple definitions are intentional.
- [ ] Relevant flag combinations and repeated identical seeds were built.
- [ ] The changed behavior was exercised in an emulator.
