# toml-cli

This is the home of the `toml` command, a simple CLI for editing
and querying TOML files.

The intent of the `toml` command is to be useful
 * in shell scripts, for consulting or editing a config file;
 * and in instructions a human can follow for editing a config file,
   as a command to copy-paste and run.

A source of inspiration for the interface is the `git config` command,
which serves both of these purposes very well without knowing anything
about the semantics of Git config files -- only their general
structure.

A key property is that when editing, we seek to *preserve formatting
and comments* -- the only change to the file should be the one the
user specifically asked for.  To do this we rely on the `toml_edit`
crate, which also underlies `cargo-edit`.  There are a few edge cases
where `toml_edit` can rearrange an oddly-formatted file (described in
the `toml_edit` documentation); but for typical TOML files, we
maintain this property with perfect fidelity.

The command's status is **experimental**.  The current interface does
not yet serve its purposes as well as it could, and **incompatible
changes** are anticipated.


## Installation

Download the archive for your system from **Releases**. Extract it and
place `toml` (Windows: `toml.exe`) in a directory on your `PATH`.

| Platform | Architectures | Archive |
| --- | --- | --- |
| Linux and OpenWrt (static musl) | amd64, arm64, armv7 | `.tar.xz` |
| Windows | amd64, arm64 | `.zip` |

For ARMv7, choose `musleabi` for soft float or `musleabihf` for hard float.

### Build from source

Run `cargo build --release --locked` in the project directory. The binary
is in `target/release/`. To install directly, run `cargo install --path . --locked`.

## Usage

### Reading: `toml get`

To read specific data, pass a *TOML path*: a sequence of *path
segments*, each of which is either:
 * `.KEY`, to index into a table or inline-table, or
 * `[INDEX]`, to index into an array-of-tables or array.

Data is emitted by default as JSON:

```
$ toml get Cargo.toml bin[0]
{"name":"toml","path":"src/main.rs"}
```

When the data is a string, the `--raw`/`-r` option prints it directly,
for convenience in contexts like a shell script:

```
$ toml get Cargo.toml dependencies.serde --raw
1.0
```

If you need a more complex query, consider a tool like `jq`, with
`toml` simply transforming the file to JSON:

```
$ toml get pyoxidizer.toml . | jq '
    .embedded_python_config[] | select(.build_target | not) | .raw_allocator
  ' -r
jemalloc
```

(The TOML path `.` is an alias for the empty path, describing the
whole file.)

### Writing: `toml set`

To edit the data, pass a TOML path specifying where in the parse tree
to put it, and then the data value to place there:

```
$ cat >foo.toml <<EOF
[a]
b = "c"
EOF

$ toml set foo.toml x.y z
[a]
b = "c"

[x]
y = "z"
```

By default, `set` prints the edited document and leaves the file unchanged.
Use `-i` or `--in-place` to save the result directly. The existing `-w` and
`--write` options work the same way.

Pass arrays as TOML, including quotes around string elements. In a POSIX
shell, wrap the array in single quotes to keep it together as one argument.

```sh
toml set -i config.toml packages.argus.install_args '["/S"]'
```

### Removing data: `toml delete` / `toml del`

Remove a key or an array element at a TOML path. `toml del` is a shorthand for
`toml delete`. The command prints the edited document and leaves the input file
unchanged by default.

```sh
$ toml delete config.toml dependencies.serde
[dependencies]
anyhow = "1"
```

Use `-i` or `--in-place` to save the result directly. The existing `-w` and
`--write` options work the same way. Array elements can be removed with an
index such as `servers[0]`.

If the path does not exist, `toml delete` exits with a failure status without
printing an error, matching the behavior of `toml get` for a missing key.

## Command reference

Run `toml --help`, `toml get --help`, `toml set --help`, or
`toml delete --help` for all options. The delete command also accepts the
`del` alias.
