# Changing behavior in the SNES ROM

Free Enterprise modifies the source ROM through F4C structured scripts, generated patches, binary patches, and asset tooling. This guide focuses on making those changes safely and integrating them with the randomizer.

## Safety model

A direct ROM edit can compile successfully and still corrupt unrelated data or crash much later. Before changing bytes:

1. Verify the exact source ROM revision and that it is headerless.
2. Search existing source and generated scripts for the target address/entity.
3. Prefer a structured F4C block over a raw patch.
4. Preserve instruction boundaries and calling conventions for code patches.
5. Document free-space ownership and table format assumptions.
6. Test combinations that may patch the same area.
7. Exercise behavior in an emulator, including save/load/reset when relevant.

Never commit the source or generated ROM.

## Addressing: bus addresses and file offsets

The project uses three related forms:

- **SNES bus address:** CPU-visible address such as `$21F200 bus`.
- **Unheadered file offset:** byte position in the expected headerless ROM.
- **Headered file offset:** unheadered offset plus the 512-byte copier header; generally avoid this because the generator expects an unheadered ROM.

Python helpers in `FreeEnt/address.py` make intent explicit:

```python
from .address import BusAddress, UnheaderedAddress

env.add_binary(BusAddress(0x21F200), [0x01, 0x02], as_script=True)
env.add_binary(UnheaderedAddress(0x12345), [0xEA, 0xEA])
```

F4C patch parameters can explicitly state address form:

```f4c
patch($21F200 bus) {
    01 02 03 04
}
```

Do not perform ad-hoc conversions in feature code. `MemoryAddress.offset()` is documented as naive and does not support crossing a bank boundary; split or deliberately recalculate cross-bank edits.

## Choosing the modification level

### Structured F4C: preferred

Use a structured block when editing an entity understood by F4C. Supported top-level types include:

- `consts`
- `event`, `eventcall`, `trigger`
- `text`
- `actor`, `npc`, `placement`
- `map`, `mapgrid`
- `shop`, `droptable`
- `formation`, `monster`
- `spellset`, `ai_script`
- `chr`, `pal`
- `patch`, `msfpatch`

The authoritative syntax is the corresponding `f4c/grammar_*.lark` and `f4c/compile_*.py`; existing files in `FreeEnt/scripts/` and `f4c/dump.*` provide practical examples.

### Static F4C file

Create a focused file under `FreeEnt/scripts/` and load it:

```python
env.add_file("scripts/my_feature.f4c")
```

Add it to `F4C_FILES` only if it is always required. Conditional features should load their scripts from Python when enabled, reducing accidental effects and generated-script noise.

### Generated F4C

When Python decides final values, generate a small declarative block:

```python
chosen_byte = env.rnd.randrange(0x100)
env.add_script(f"patch ($21F200 bus) {{ {chosen_byte:02X} }}")
```

Generated F4C is visible in `.script` and can be processed/rescripted consistently.

### Binary patches

Use `env.add_binary` or `f4c.BytesPatch` for content not naturally represented as F4C. Keep payloads small and explain address ownership. `as_script=True` turns bytes into a visible `patch` block.

Repository binary files under `FreeEnt/binary_patches/` are appropriate for large opaque payloads, but they are harder to review and maintain than source.

## Editing structured game content

### Constants

Constants provide symbolic names for numeric values and are processed before other F4C blocks:

```f4c
consts(example) {
    $01 Enabled
    $02 Alternate
}
```

A constant is referenced with its family, such as `#example.Enabled`, where supported by a grammar. Reuse established constant families in `FreeEnt/scripts/default.consts` and related scripts rather than duplicating values.

### Events and event calls

Events describe map/gameplay sequences. A minimal conceptual example:

```f4c
event($10) {
    message $20
    give item #item.Package
    set #ExampleComplete
}
```

Actual commands and argument forms are defined by `f4c/grammar_event.lark`, `f4c/event_common.py`, and existing event scripts. When replacing an event:

- preserve progression flags that other events test;
- preserve vehicle/map state and party assumptions;
- account for objectives and randomized assignments;
- test entering from every reachable route; and
- verify event completion, re-entry, and save/load behavior.

### Text

F4C text blocks can target known text records or addresses. Keep within the target's storage/layout constraints and verify control codes and line wrapping in-game.

```f4c
text(bank 1 message $A0) {
    Example message__
}
```

`f4c.encode_text()` is available when Python needs encoded FF4 text bytes. It removes a trailing terminator from the encoded result. Do not assume ASCII byte values.

### Monsters, formations, AI, shops, actors, and maps

Prefer copying the shape of a nearby existing script or `f4c/dump.*` entry and changing the smallest necessary fields. These structures often have coupled indexes or fixed sizes. Verify both the compiler grammar and runtime behavior; a syntactically valid formation may still be unwinnable or graphically invalid.

## Preprocessor-driven ROM behavior

The randomizer preprocesses F4C before compilation. This is useful when a static script has flag-dependent or generated sections.

### Conditional body

```f4c
// %if flags:example_mode%
patch($21F200 bus) { 01 }
// %else%
patch($21F200 bus) { 00 }
// %end%
```

### Replace a default region

```f4c
event($10) {
    // %example event body%
    give item #item.Cure1
    // %end%
}
```

Python can replace the body:

```python
env.add_substitution("example event body", "give item #item.Package")
```

### Inline generated value

```f4c
patch($21F200 bus) { {% example byte:00 %} }
```

For complete syntax and caveats, see [F4C and preprocessing](f4c-and-preprocessor.md).

## Raw data-table patches

Before patching a table, determine:

- base address;
- record length;
- index range;
- endianness;
- bitfield semantics;
- whether another feature relocates or rewrites it; and
- whether postprocessing updates pointers/checksums.

Example of writing a two-byte little-endian value into a fixed record:

```python
from .address import UnheaderedAddress

TABLE_BASE = 0x12345
RECORD_SIZE = 4
record_index = 7
value = 0x3456
address = UnheaderedAddress(TABLE_BASE + record_index * RECORD_SIZE)
env.add_binary(address, [value & 0xFF, (value >> 8) & 0xFF], as_script=True)
```

Use named constants and explain the table format. Validate the final index and computed range before emitting bytes.

## 65816 machine-code changes

F4C `patch`/`msfpatch` sources are used for low-level changes. Machine-code work requires particular care:

- Know whether the CPU is in 8- or 16-bit accumulator/index mode at entry and exit.
- Preserve registers and processor flags required by the caller.
- Preserve the data bank/program bank/direct-page assumptions.
- Replace whole instructions, never a partial instruction.
- If hooking, reproduce overwritten instructions unless deliberately removing them.
- Use the correct return (`RTS`, `RTL`, `RTI`) for the calling convention.
- Keep branches in range and do not cross banks accidentally.
- Ensure claimed free space is not used by another script/asset.
- Verify all call sites if modifying a shared routine.

A conceptual hook layout is:

```f4c
// Illustrative bytes only; do not copy without assembling/verifying them.
patch($008000 bus) {
    22 00 F2 21   // JSL $21F200
    EA            // padding replacing a complete overwritten instruction region
}

patch($21F200 bus) {
    // custom routine bytes, preserved original behavior as needed, then RTL
    6B
}
```

Do not hand-author nontrivial opcodes from memory. Assemble and disassemble them with trusted tools, then verify in an emulator debugger. Include comments with entry/exit contract and overwritten original instructions.

## Graphics and binary assets

F4C supports `chr` and `pal` blocks, and the repository includes compiled song/Zeromus assets plus import tooling in `fetools/`. For assets:

- preserve expected dimensions, bpp, palette count, and compression/encoding;
- regenerate source-derived assets with the relevant tool rather than editing compiled output blindly;
- update catalogs when selection is catalog-driven;
- test vintage/alternate presentation flags when relevant; and
- respect copyright: do not add assets you cannot redistribute.

## Rescripting an already generated FE ROM

The `rescript` command can extract the embedded generated F4C script or apply changes while preserving annotated raw patches:

```bash
python -m FreeEnt "$CLEAN_ROM" rescript generated-fe.smc --extract
python -m FreeEnt "$CLEAN_ROM" rescript generated-fe.smc \
  --script generated-fe.smc.script.f4c \
  --output generated-fe.rescript.smc
```

It also supports swapping delimited Zeromus, harp, and names blocks. Rescripting is useful for investigation and one-off experimentation, but maintainable product changes belong in source Python/F4C so every seed receives them correctly.

## Collision and regression checks

Search source and final script for addresses and symbols:

```bash
rg -n "21F200|\$21F200" FreeEnt f4c
rg -n "21F200|\$21F200" /tmp/my-build.smc.script
rg -n "MyRoutine|Rando_" /tmp/my-build.smc.symbols
```

Then test:

- the feature alone;
- all relevant mutually compatible feature combinations;
- the same seed twice;
- a representative spread of seeds;
- new game and existing save behavior, if compatible;
- every entrance/re-entry path for event changes; and
- all battle phases for combat changes.
