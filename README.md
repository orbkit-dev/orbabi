# orbabi

Declarations for the PlayStation 4's system API, generated: C headers (`include/orbis/`), a manual
page for every declared function (`man/man3/`), the report of which libc functions the system
provides (`include/libc-report.md`) and the public site (`site/`).

Every file here is **generated** by [orbatlas](https://github.com/orbkit-dev/orbatlas)'s `atlas-cli`
from [orbdata](https://github.com/orbkit-dev/orbdata), and **never edited by hand**. Every count,
width, offset and size in a header comes from a measurement of a binary Sony shipped, recorded in
orbdata with the image and the firmware it came from; every name comes from a file a person wrote.
Each header asserts its sizes and offsets with `_Static_assert`, and names where its facts came from.
A wrong declaration is fixed in orbdata (or in orbatlas) and this tree generated again.

`orbabi.toml` records the orbdata commit and the orbatlas commit the tree was generated from.

## Generating it again

With orbatlas built (its README has how) and orbdata checked out at the commit `orbabi.toml` names,
run atlas-cli inside orbdata with every output pointed here (`atlas-cli` is
`cargo run --release --manifest-path <orbatlas>/Cargo.toml -p atlas-cli --`):

```sh
cd <orbdata>
atlas-cli generate    --out <orbabi>/include/orbis
atlas-cli libc-report --out <orbabi>/include/libc-report.md
atlas-cli manuals     --out <orbabi>/man
atlas-cli site        --out <orbabi>/site --include <orbabi>/include
```

The same four lines with `--check` compare this tree with a fresh generation instead of writing: each
exits 0 when every file is what it would write and nothing else is there, and 1, naming each file,
when one is not.

The history up to the first commit of orbabi's own is ps4-abi's, cut to `include/` and `man/`.
