# Free Enterprise 4 developer documentation

This directory explains how Free Enterprise 4 turns a clean **Final Fantasy II US v1.1, headerless SNES ROM** into a deterministic randomized ROM, and how to extend both the Python randomizer and the ROM-side behavior.

> **ROM ownership and backups:** the project does not include a commercial ROM. Use a legally obtained dump, keep an untouched backup, and do development against copies. The generator expects an unheadered ROM; a 512-byte copier header shifts every file offset and will make direct patches unsafe.

## Documentation map

| Document | Start here when… |
|---|---|
| [Architecture](architecture.md) | You want the end-to-end build flow, important packages, data flow, or extension points. |
| [Development workflow](development-workflow.md) | You need to set up the project, build a seed, inspect output, debug, or validate a change. |
| [Adding randomizer features](adding-randomizer-features.md) | You are implementing a new flag, randomized choice, database field, spoiler entry, or Python randomizer module. |
| [Changing the SNES ROM](rom-modification-guide.md) | You need to change events, text, data tables, graphics, raw bytes, or 65816 behavior. |
| [F4C and preprocessing reference](f4c-and-preprocessor.md) | You need examples of the script language, constants, patch blocks, or conditional/substitution syntax. |
| [F4C scripting cookbook](f4c-scripting-cookbook.md) | You want a hands-on, example-heavy guide to writing events, text, patches, shops, battles, maps, and generated scripts. |

## The shortest useful mental model

A build has two cooperating layers:

1. **Python chooses the seed's content.** `FreeEnt/generator.py` creates an `Environment`, invokes randomizer modules, and gathers scripts, substitutions, binary patches, assignments, metadata, and spoilers.
2. **F4C writes those choices into a ROM.** Scripts under `FreeEnt/scripts/`, generated script fragments, and byte patches are compiled by the `f4c` package against the clean source ROM.

A typical feature therefore has a Python half, a ROM-script half, or both:

```text
flags + seed + version + salts
              |
              v
        Python randomizers
   (choose content and emit edits)
              |
              v
       ScriptPreprocessor
 (resolve conditions/substitutions)
              |
              v
          f4c.compile
 (write structured data and patches)
              |
              v
 ROM + script + symbols + spoiler logs
```

## Suggested reading paths

### Add a small, always-on ROM fix

1. Read [Changing the SNES ROM](rom-modification-guide.md).
2. Add a focused `.f4c` file under `FreeEnt/scripts/`.
3. Add it to `F4C_FILES` in `FreeEnt/generator.py` if it must always load, or call `env.add_file(...)` from the appropriate module if conditional.
4. Build with a fixed seed and compare generated `.script`, `.symbols`, and ROM behavior.

### Add a flag-controlled feature

1. Read [Adding randomizer features](adding-randomizer-features.md#worked-example-add-a-flag-controlled-feature).
2. Add the flag to `FreeEnt/flagspec.txt` and regenerate compiled flag artifacts.
3. Implement the decision in an existing or new `*_rando.py` module.
4. Emit F4C, substitutions, or byte patches through the `Environment` API.
5. Add spoiler output and validate both enabled and disabled builds.

### Investigate an existing feature

Search from the flag slug, script name, constant, or ROM address:

```bash
rg "shops_free" FreeEnt
rg "scripts/free_items.f4c" FreeEnt
rg "21f0d0|\$21F0D0" FreeEnt f4c
rg "#item.Excalibur" FreeEnt/scripts FreeEnt/*.py
```

Then inspect the final generated `.script`; it is the most direct record of what F4C received for a particular seed.

## Important cautions

- **Determinism is a feature contract.** Use `env.rnd`, not module-level `random`. Reordering random calls can change every downstream choice for the same seed.
- **Module order is meaningful.** The generator runs every module's `setup`, then every module's `apply`, then every module's `validate`. Shared `env.meta`, reward, and assignment data create dependencies.
- **Address spaces are not interchangeable.** Be explicit about SNES bus addresses versus headerless file offsets. See [Addressing](rom-modification-guide.md#addressing-bus-addresses-and-file-offsets).
- **Direct patches can silently collide.** Search for an address before claiming it, use generated symbols when possible, and test combinations of flags.
- **Do not edit generated artifacts without editing their source.** For example, `flagspec.pickle` and `server/srcdata/flagspec.js` are generated from `flagspec.txt`.
- **The source ROM is an input, never a repository asset.** Do not commit ROMs, generated randomized ROMs, secrets, or copyrighted extracted assets.
