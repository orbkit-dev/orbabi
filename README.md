# orbabi

Declarations for the system API of the PlayStation 4 and the PlayStation 5, generated: C headers for
each console (`include/orbis/`, `include/prospero/`) and common ones that choose between them
(`include/orbabi/`), a manual page for every declared function (`man/man3/`), the report of which libc
functions the system provides (`include/libc-report.md`) and the public site (`site/`), served at
[abi.orbkit.dev](https://abi.orbkit.dev).

Every file here is **generated** by [orbatlas](https://github.com/orbkit-dev/orbatlas)'s `atlas-cli`
from [orbdata](https://github.com/orbkit-dev/orbdata), and **never edited by hand**. Every count,
width, offset and size in a header comes from a measurement of a binary Sony shipped, recorded in
orbdata with the image and the firmware it came from; every name comes from a file a person wrote.
Each header asserts its sizes and offsets with `_Static_assert`, and names where its facts came from.
A wrong declaration is fixed in orbdata (or in orbatlas) and this tree generated again.

`orbabi.toml` records the orbdata commit and the orbatlas commit the tree was generated from.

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
