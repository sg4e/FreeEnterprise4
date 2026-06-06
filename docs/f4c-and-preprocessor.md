# F4C and script preprocessor reference

This is a practical project-specific guide, not a complete formal language specification. The authoritative implementation lives in `f4c/grammar*.lark` and `f4c/compile_*.py`; use checked-in scripts and `f4c/dump.*` as examples.

For a longer hands-on guide with many complete and end-to-end examples, see the [F4C scripting cookbook](f4c-scripting-cookbook.md).

## Compilation inputs

`f4c.compile(input_rom, output_rom, *scripts, options=...)` accepts:

- script file paths;
- raw F4C strings;
- F4T/text content; and
- `f4c.BytesPatch` objects.

The compiler parses top-level blocks, processes constants first, dispatches blocks by type, applies raw byte patches, performs postprocessing, and writes the ROM.

## Top-level block shape

Most F4C code follows:

```f4c
block_type(parameters) {
    body
}
```

Comments may use `// line comment` or `/* multi-line comment */`. Braces inside a body are tracked, allowing nested command structures. Top-level recognized block types currently include:

```text
consts event text trigger ai_script placement map mapgrid npc eventcall
shop actor droptable formation monster spellset patch msfpatch chr pal
```

Unknown top-level block types are reported and skipped by the compiler, so a typo may not fail as loudly as expected. Always inspect compiler output and generated behavior.

## Constants

Constants map identifiers to numeric values and are compiled before other block types:

```f4c
consts(example) {
    $00 Disabled
    $01 Enabled
    10 DecimalTen
}
```

The body is a sequence of value/name pairs. Values may be `$`-prefixed hexadecimal or decimal. References generally use `#family.Name`, subject to a block grammar's accepted value forms.

Existing constant families in `FreeEnt/scripts/default.consts` cover common actors, jobs, music, sounds, items, maps, flags, and more. Prefer symbolic constants because they communicate intent and survive many data-layout changes better than magic numbers.

## Patch blocks

A patch writes explicit bytes at an address:

```f4c
patch($21F200 bus) {
    01 02 03 04
}
```

Patch bodies accept hexadecimal byte strings. They can also emit constants with one or more leading `#` characters; each leading `#` emits another low-order byte from the resolved constant value:

```f4c
patch($21F200 bus) {
    #example.Enabled
    ##example.SomeSixteenBitValue
}
```

Use an explicit address type and verify output. Patch blocks are powerful but do not understand the semantic structure being overwritten.

## Structured blocks

Each structured type has its own grammar and compiler. Common sources of truth:

| Type | Grammar/compiler/examples |
|---|---|
| Events | `f4c/grammar_event.lark`, `f4c/compile_event.py`, `FreeEnt/scripts/*.f4c`, `f4c/dump.events.f4c` |
| Text | `f4c/grammar_text.lark`, `f4c/compile_text.py`, `f4c/dump.text.f4t` |
| Monsters/formations/AI | `f4c/grammar_monster.lark`, `grammar_formation.lark`, `grammar_ai.lark`, matching compiler modules and dumps |
| Maps/NPCs/triggers/placements | matching `grammar_*.lark`, compiler modules, and dumps |
| Shops/actors/spell sets/drop tables | matching grammar/compiler modules and dumps |
| Graphics | `f4c/grammar_gfx.lark`, `f4c/compile_gfx.py` |

When learning a block:

1. Find an existing block of the same type.
2. Read the grammar to understand accepted tokens and alternatives.
3. Read the compiler to understand defaults and ROM representation.
4. Make the smallest change possible.
5. Compile and test in-game.

## Free Enterprise preprocessing

Before F4C compilation, `FreeEnt/script_preprocessor.py` processes line-oriented directives in comments. Directives end a line and use `%` delimiters:

```f4c
// %directive or substitution name%
```

### Region substitution

A named opening delimiter and `%end%` surround a default region:

```f4c
event($10) {
    // %example reward%
    give item #item.Cure1
    // %end%
}
```

Python:

```python
env.add_substitution("example reward", "give item #item.Package")
```

If the exact key exists, the preprocessor inserts its value and blanks the default region. If it does not exist, the default region remains. Substitution keys are exact strings after surrounding whitespace is stripped.

### Inline substitution

```f4c
patch($21F200 bus) { {% example byte %} }
patch($21F201 bus) { {% optional example byte:00 %} }
```

Python:

```python
env.add_substitution("example byte", "7F")
```

If an inline key has no value and no `:default`, preprocessing raises `BuildError`. Defaults are useful when the unchanged/disabled behavior is safe and explicit.

### Flag conditions

```f4c
// %if flags:example_mode%
patch($21F200 bus) { 01 }
// %elif flags:other_mode%
patch($21F200 bus) { 02 }
// %else%
patch($21F200 bus) { 00 }
// %end%
```

Space-separated flags after `flags:` must all satisfy the requested state. Prefix a flag with `~` to require it to be absent:

```f4c
// %if flags:example_mode ~vintage%
// included only when example_mode is on and vintage is off
// %end%
```

The preprocessor also accepts legacy forms such as `flag NAME on/off` and a direct `flags:` directive, but new code should prefer the clearer `if flags:` form.

### Test-setting conditions

```f4c
// %if test:example_case%
patch($21F200 bus) { FF }
// %end%
```

A test condition is satisfied when the key exists in `env.options.test_settings` and its value is truthy. Test settings are developer controls, not stable user-facing flags.

### Toggle conditions

Python:

```python
env.add_toggle("example_enabled")
```

F4C:

```f4c
// %if example_enabled%
patch($21F200 bus) { 01 }
// %end%
```

Any condition that does not start with `flags:` or `test:` is treated as a toggle name and checks membership in `env.toggles`. Toggled conditions are useful for internal feature composition when adding a public flag would be inappropriate.

### Conditional limitations

The preprocessor maintains a single simple conditional/substitution state while scanning lines. Avoid nested preprocessor regions. Keep directives on their own comment lines, balance every opening directive with `%end%`, and use F4C's own nested braces only inside the selected body.

Malformed or unexpected `if`/`elif`/`else`/`end` sequences raise `BuildError` with nearby source context.

## Python emission examples

### Static file with an inline value

```python
value = env.rnd.randrange(256)
env.add_substitution("example byte", f"{value:02X}")
env.add_file("scripts/example.f4c")
```

```f4c
patch($21F200 bus) { {% example byte %} }
```

### Generated patch

```python
env.add_script("patch ($21F200 bus) { 01 02 03 }")
```

### Generated bytes rendered as F4C

```python
from .address import BusAddress

env.add_binary(BusAddress(0x21F200), [1, 2, 3], as_script=True)
```

This renders a `patch` block into the assembled script. Without `as_script=True`, it becomes a separate raw binary patch.

### Text encoding

```python
import f4c

encoded = f4c.encode_text("Example")
env.add_binary(BusAddress(0x21F200), encoded, as_script=True)
```

FF4 text is not ASCII. Verify control codes, terminators, available space, and in-game rendering.

## Diagnosing F4C/preprocessor issues

1. Build with `--recompile` and an explicit output path.
2. Search the output `.script` for the expected block, directive replacement, or address.
3. If it is absent, inspect Python flag checks and `env.add_*` calls.
4. If the wrong branch remains, inspect exact flag slugs/toggles/test keys.
5. If compilation fails, reduce to the smallest block and consult its grammar/compiler.
6. If compilation succeeds but behavior is wrong, inspect final bytes and debug the ROM in an emulator.

Useful searches:

```bash
rg -n "add_substitution\(|add_toggle\(|add_file\(|add_script\(" FreeEnt
rg -n "// %if|// %elif|// %else|// %end|{%" FreeEnt/scripts
rg -n "block_processors" f4c/compile.py
rg -n "process_.*_block" f4c/compile_*.py
```
