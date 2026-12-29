# Enshrouded Modding Tools

A collection of unofficial tools for modding the game Enshrouded.

## Enshrouded Mod Loader (EML)

A tool used to load mods for the game Enshrouded.  

Documentation can be found [here](https://brabb3l.github.io/kfc-parser).  

## Discord Server

Join our [Discord server](https://discord.gg/HKKyeMsKfW) to talk about EML and Enshrouded modding in general.

## KFC Parser CLI (deprecated)

- Unpacking and repacking (1:1) all types of descriptor files.
- Extracting reflection data from the enshrouded executable. (Only windows x64)
- Disassembling and assembling of impact programs.

Refer to the [CLI documentation](crates/cli-legacy/README.md) for usage instructions.

## ShroudForge releases

Open **Actions → Build Release Binaries → Run workflow**, select `main`, and enter
a version such as `0.3.0`. It must match the workspace version in `Cargo.toml` and
the updated `Cargo.lock`. Leave the version empty to build without publishing.

After the parser tests and all four Windows release builds pass, the workflow
creates the tag and release `sf-v0.3.0`, with `dbghelp.dll`, `dinput8.dll`, `emm.exe`,
and `kfc-parser.exe` attached. It publishes only after all four files are uploaded.
Existing releases are never overwritten. Pushing an `sf-v*` tag also runs this
release process, using the version from the tag.
