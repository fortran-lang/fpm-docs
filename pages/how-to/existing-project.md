# Using fpm with an existing project

This guide shows how to start using fpm on Fortran code that already exists, without recreating the project from scratch.

## Add a manifest with `--backfill`

By default `fpm new` refuses to write into a directory that already exists.
With the `--backfill` option, the directory may exist, and fpm creates only the files and directories that are missing: existing files are never overwritten.
Run it from the root of the project, passing `.` as the project name:

```{code-block} text
❯ cd my_solver
❯ fpm new . --bare --backfill
```

The `--bare` option adds only the ``fpm.toml`` manifest and a ``README.md``, without the default directories and placeholder sources.
The project *name* is taken from the directory name, and the *author* and *maintainer* entries from your git configuration:

```{code-block} toml
:caption: fpm.toml
name = "my_solver"
version = "0.1.0"
license = "license"
author = "Jane Doe"
maintainer = "jane.doe@example.com"
copyright = "Copyright 2026, Jane Doe"
```

:::{note}
Without `--bare`, `fpm new . --backfill` also creates whichever of ``src/``, ``app/`` and ``test/`` are missing, each with a placeholder source file.
This is handy for completing a project already in the fpm layout, but in an existing code base those placeholders usually have to be deleted again.
:::

The manifest does not list any sources yet, so fpm has nothing to build until you either move the sources into the standard layout or describe the current one in the manifest.
The examples below assume a project with a module in ``solver.f90`` and a main program in ``main.f90``, both at the root.

## Option 1: move the sources into the standard layout

fpm finds the sources on its own when they follow the standard layout: modules and procedures in ``src/``, main programs in ``app/``, and test programs in ``test/``.

```{code-block} text
❯ mkdir src app
❯ git mv solver.f90 src/
❯ git mv main.f90 app/
❯ fpm run
 solved
```

No further entries in the manifest are needed.
This is the recommended layout, in particular for packages meant to be used as dependencies of other projects.

## Option 2: keep the current layout

If the sources cannot move, point the manifest to them instead.
The *source-dir* entry of the [library configuration](../spec/manifest.md#library-configuration) sets where the library sources are, and an [executable target](../spec/manifest.md#executable-targets) names the file with the main program:

```{code-block} toml
:caption: fpm.toml
:emphasize-lines: 8-14
name = "my_solver"
version = "0.1.0"
license = "license"
author = "Jane Doe"
maintainer = "jane.doe@example.com"
copyright = "Copyright 2026, Jane Doe"

[library]
source-dir = "."

[[executable]]
name = "my_solver"
source-dir = "."
main = "main.f90"
```

```{code-block} text
❯ fpm run
[100%] Project compiled successfully.
 solved
```

fpm scans the library *source-dir* recursively, so sources in subdirectories are found too.
Use the [*auto-executables* and *auto-tests*](../spec/manifest.md#automatic-target-discovery) entries if the automatic discovery of ``app/`` and ``test/`` gets in the way.

## Options of `fpm new`

- `--backfill` - Allow the project directory to exist, and create only the files and directories that are missing
- `--bare` - Create only ``fpm.toml`` and ``README.md``, with no directories or sample sources
- `--full` - Write an extensively commented ``fpm.toml`` and also create ``example/``
- `--lib`, `--src` - Create only ``src/`` with a placeholder module
- `--app` - Create only ``app/`` with a placeholder main program
- `--test` - Create only ``test/`` with a placeholder test program
- `--example` - Create only ``example/`` with a placeholder program

Without any of `--lib`, `--app`, `--test` and `--example`, fpm creates ``src/``, ``app/`` and ``test/``.
The options combine: for instance, in a project started with `fpm new my_solver --lib`, running `fpm new my_solver --full --backfill` adds the missing ``app/``, ``test/`` and ``example/`` directories.
Run `fpm help new` for the full description.

:::{admonition} Summary
:class: tip
In this guide you learned how to:

- Add a manifest to an existing project with `fpm new . --bare --backfill`
- Move the sources into the standard fpm layout
- Or keep the current layout and describe it in the manifest
:::
