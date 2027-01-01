<p align="center">
  <img src="assets/banner.svg" width="100%" alt="orbabi: C headers and manual pages for the system API of the PlayStation 4 and 5, generated from measurements">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/consoles-PS4%20%7C%20PS5-3355dd" alt="PS4 and PS5">
  <img src="https://img.shields.io/badge/for-C%20%7C%20C%2B%2B-3355dd" alt="For C and C++">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-Unlicense-3355dd" alt="Licence: Unlicense"></a>
  <a href="#proudly-vibecoded"><img src="https://img.shields.io/badge/proudly-vibecoded-7844ff" alt="Proudly vibecoded"></a>
</p>

<p align="center">
  <a href="#using-the-headers">Using the headers</a> ·
  <a href="#manual-pages">Manual pages</a> ·
  <a href="#how-it-is-made">How it is made</a> ·
  <a href="#generating-it-again">Generating it again</a> ·
  <a href="#licence">Licence</a>
</p>

Sony does not publish the headers of its consoles. These are worked out from the consoles' own libraries: more than 1,100 functions of
the PlayStation 4 and 1,300 of the PlayStation 5, in 45 and 44 headers, each function with a manual page.

```c
/**
 * @brief Reads the current state of an open pad.
 *
 * When there is no new state and the device is connected, the function gives
 * the last state again. For a device that is not connected, it gives a
 * neutral state.
 *
 * @param handle Handle of the pad from scePadOpen.
 * @param data Receives the state of the pad, 0x78 bytes.
 *
 * @return 0 on success. A negative error code on failure.
 */
int32_t scePadReadState(int32_t handle, ScePadData *data);
```

**Want to write a program?** Take [orbsdk](https://github.com/orbkit-dev/orbsdk): it has these headers, the compiler and the libraries.

| Here | What it is |
|---|---|
| 🎮 `include/orbis/`, `include/prospero/` | the headers of the PlayStation 4 and of the PlayStation 5 |
| 🔀 `include/orbabi/` | common headers, which choose the console's own |
| 📄 `man/orbis/`, `man/prospero/` | a manual page for every declared function |
| 📋 `include/libc-report.md` | which functions of libc the system provides |
| 🌐 `site/` | the same as a website, which is not online yet |

## Using the headers

Put `include/` on the compiler's include path. A program for both consoles includes the common header:

```c
#include <orbabi/libScePad.h>
```

It includes `orbis/libScePad.h` where `__ORBIS__` is defined and `prospero/libScePad.h` where
`__PROSPERO__` is. Neither, both, or a library that the console does not have stops the build with a
message. The common header declares nothing itself, so where the two consoles declare a function
differently, the program sees the difference. A program for one console may include that console's
header directly.

`include/orbabi/libraries.json` lists, for each common header, the library and the module on each
console, for a script that links: a library's name can differ (`libSceSaveData` on PlayStation 4 is
`libSceSaveData_native` on PlayStation 5).

## Manual pages

```sh
man -M "$PWD/man/prospero" scePadReadState   # or man/orbis
```

## How it is made

Every file in `include/`, `man/` and `site/` is **generated** by [orbatlas](https://github.com/orbkit-dev/orbatlas) from
[orbdata](https://github.com/orbkit-dev/orbdata), and never edited by hand.

- **Measured:** the sizes, offsets, widths and counts come from a binary that Sony shipped. orbdata records the image and the firmware.
- **Chosen:** a name, a type or a description that no measurement gives is a choice. orbdata keeps its source.
- **Checked:** the headers assert sizes and offsets with `_Static_assert`, so your compiler checks them too.
- **Open about gaps:** a comment above a function says which parts of its declaration no measurement supports.

`orbabi.toml` names the commits of orbdata and orbatlas behind this tree.

**Found a mistake?** Open [an issue in the community repository](https://github.com/orbkit-dev/community/issues). It is fixed in
[orbdata](https://github.com/orbkit-dev/orbdata), and this tree is generated again.

## Generating it again

With orbatlas built (its README has how) and orbdata checked out at the commit `orbabi.toml` names,
run atlas-cli inside orbdata with every output pointed here (`atlas-cli` is
`cargo run --release --manifest-path <orbatlas>/Cargo.toml -p atlas-cli --`):

```sh
cd <orbdata>
atlas-cli generate    --out <orbabi>/include
atlas-cli libc-report --out <orbabi>/include/libc-report.md
atlas-cli manuals     --out <orbabi>/man
atlas-cli site        --out <orbabi>/site --include <orbabi>/include
```

The same four lines with `--check` compare this tree with a fresh generation instead of writing: each
exits 0 when every file is what it would write and nothing else is there, and 1, naming each file,
when one is not.

The history up to the first commit of orbabi's own is ps4-abi's, cut to `include/` and `man/`.

## The repositories

| Repository | Holds |
|---|---|
| 🧰 [orbsdk](https://github.com/orbkit-dev/orbsdk) | the SDK: write C and C++ for both consoles |
| 📖 **orbabi** | the generated headers and manual pages |
| 📏 [orbdata](https://github.com/orbkit-dev/orbdata) | the measurements, and the names chosen for what they cannot show |
| 🔬 [orbatlas](https://github.com/orbkit-dev/orbatlas) | the tool that measures, names and generates |

## Proudly vibecoded

OrbKit is made by one person and a lot of Claude. Here that means that language models chose most of the names and wrote most of the
descriptions, by reading the disassembly. orbdata records the model and the instruction behind each one, so you can check
them. A description can still be wrong, and a correction is welcome.

## Licence

What orbatlas generates here is released under the Unlicense (`LICENSE`, and a copy as `UNLICENSE` in
`include/`, `man/` and `site/`): use it for anything, no conditions.

Not covered, because it is not the owner's to license:

- text copied from FreeBSD's manual pages, in the headers, the manual and the site. It keeps its BSD
  notices, which are in the `LICENSE-FreeBSD` beside it.
- the names of Sony's functions, structures and constants. They are facts of the interface they belong
  to; this repository claims nothing in them. The headers of names (`*.names.h`) use lists that others
  collected, and each says which: [ps4libdoc](https://github.com/idc/ps4libdoc) (it states no licence) and
  [ps5rs](https://github.com/claimore22/ps5rs) (GPL-2.0-only; its README says that its names were
  sourced from [SharpEmu](https://github.com/sharpemu/sharpemu)'s community catalog, GPL-2.0). Only
  names are taken from them, and each one hashes to the NID of a measured export.

This project is not affiliated with or endorsed by Sony Interactive Entertainment. "PlayStation" is a
trademark of Sony Interactive Entertainment Inc.
