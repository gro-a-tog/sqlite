# SQLite

This repository holds the amalgamation of [SQLite](https://sqlite.org/) as a
Zig package, for a program that compiles SQLite into itself. SQLite is in the
public domain.

SQLite keeps its history in Fossil, and its build joins the many files of its
source tree into one C file, the amalgamation. This repository is not a copy
of that history. It holds three files of one release, unchanged:

| File | What it is |
|---|---|
| `sqlite3.c` | The whole library as one C file. |
| `sqlite3.h` | The interface that a program includes. |
| `sqlite3ext.h` | The interface that a loadable extension includes. |

The release archive also holds `shell.c`, the source of the `sqlite3`
command-line program. This repository leaves it out.

## Where the files come from

The files come from release 3.54.1 of 2026-10-16. `sqlite3.h` names the
check-in that upstream built it from, in `SQLITE_SOURCE_ID`:

```text
2026-10-16 14:45:20 555e07ef33f69a0957d24d8e555b702464a131d6f1607f4c3c1e4551e8e6ca76
```

The archive is this one:

```text
https://sqlite.org/2026/sqlite-amalgamation-3540100.zip
```

sqlite.org publishes the SHA3-256 of every archive on its download page,
<https://sqlite.org/download.html>. On 2026-11-22 the downloaded archive
matched the published value, and its size matched too: 2,990,966 bytes.

| File | SHA3-256 |
|---|---|
| `sqlite-amalgamation-3540100.zip` | `92281c86e2957f9b9305890f9ac04204caa7b677cc868dc326d942689df28e30` |
| `sqlite3.c` | `e2b869d3003b33c942b7dd7063604fbc53553e1b66609570df39b9b7b558ee81` |
| `sqlite3.h` | `15ef3f5dbc4a7a980f828fa0d1e473cee5a124e7bb77e9bc70fc0bfa3f9a2af8` |
| `sqlite3ext.h` | `5e113c4c0442f2f1b3345d44cbe4b82fad45f2fc0c35f0ed4eef27fb8f1cb394` |

The same files have these SHA-256 checksums, for a machine that has
`sha256sum` and no SHA3:

| File | SHA-256 |
|---|---|
| `sqlite-amalgamation-3540100.zip` | `0a9c8e34352dad46006aa82836d5383bff9dc6bc9ce5a60553c05aa30e6ad1f9` |
| `sqlite3.c` | `0c657666d819f261cc4007526ad57e1669de9949df7a8ea847aa284a2bf0ee52` |
| `sqlite3.h` | `d6c84557261893439b341d2e6c35187ae3ea24fbfd843ad94616f72d89242b8c` |
| `sqlite3ext.h` | `48963abfefb41ac329ef9d706acb5eadba952a99a748285c9ded6b5e0942721b` |

To check a clone, run one of these in it:

```sh
openssl dgst -sha3-256 sqlite3.c sqlite3.h sqlite3ext.h
sha256sum sqlite3.c sqlite3.h sqlite3ext.h
```

## Using it in a build

Add the package to `build.zig.zon`, pinned by commit:

```sh
zig fetch --save git+https://github.com/gro-a-tog/sqlite#<commit>
```

The package has no build script. A `build.zig` compiles `sqlite3.c` with the
compile-time options it chooses and adds the directory that holds
`sqlite3.h`:

```zig
const sqlite = b.dependency("sqlite", .{});
module.addCSourceFile(.{
    .file = sqlite.path("sqlite3.c"),
    .flags = &.{"-DSQLITE_THREADSAFE=1"},
});
module.addIncludePath(sqlite.path(""));
```

[zig-sqlite3](https://github.com/gro-a-tog/zig-sqlite3) compiles SQLite
from this package and binds it for Zig. Its README lists the compile-time
options it uses, and its
[docs/compiling.md](https://github.com/gro-a-tog/zig-sqlite3/blob/master/docs/compiling.md)
says why it uses each one.

## Taking a new release

1. Open <https://sqlite.org/download.html>. The list in the comment at the
   end of the page has one line for each archive, with its version, its
   path, its size and its SHA3-256. The amalgamation is the line whose path
   ends in `sqlite-amalgamation-<number>.zip`. The number spells the version
   with two digits for each part after the first and two zeros at the end,
   so 3.54.1 is 3540100.
2. Download the archive and compare its SHA3-256 with the page:

   ```sh
   openssl dgst -sha3-256 sqlite-amalgamation-<number>.zip
   ```

3. Unpack it, and replace `sqlite3.c`, `sqlite3.h` and `sqlite3ext.h` with
   the files in it.
4. Update this README: the release and its date, the source ID, the address
   of the archive and the checksums. Update the version in
   `build.zig.zon`.
5. Commit. Programs pin this repository by commit, so a commit that was
   reachable once stays reachable. Never rewrite the history, force a push,
   or delete a branch or a tag.
