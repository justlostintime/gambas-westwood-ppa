# gambas-westwood packages

[Gambas](https://gambas.sourceforge.net) packages for Ubuntu 24.04 (noble) and systems based on it, such as Linux
Mint 22, amd64 only. This is the development version of Gambas (master) with the few changes listed below. It is an
unofficial build, not made by the Gambas project.

## Differences from standard Gambas

| Change | Standard Gambas | This build |
|---|---|---|
| **JIT compiler** (`gb.jit`) | runs an external C compiler (gcc or clang), which must be installed | compiles inside the Gambas process with [TinyCC](https://repo.or.cz/tinycc.git) (libtcc); no C compiler or C development files needed |
| **TinyCC** | not included | a private copy in `/usr/lib/gambas3/tcc`, part of the package `gambas3-runtime` |
| **AppImages made by the IDE** | not compressed with the current development version of appimage-builder | compressed with gzip, less than half the size in our test |
| **`Quit` in a `Catch`** of a `Fast` function | can abort with "Stack mismatch in JIT function", depending on the C compiler and its options | fixed |
| **`Quit` in a `Try`** of a `Fast` function | is ignored, the program goes on | quits |
| **Memory in `Fast` functions** | the text, object or variant returned by a function is lost after an error, or in the condition of an `If` or `While` | always freed |
| **Waiting for a process** inside the `Read` event of another process | can crash the program, since the Gambas master of 24 December 2026 | fixed |
| **D-Bus objects made with Gambas** (`gb.dbus`) | methods that return a type defined in the program are missing from the description other programs read, so some calls from Python fail; GLib rejects the description of an object that has signals with arguments | complete and valid |

- Programs run without a C compiler. The IDE still installs gcc, because the tools it uses to make packages need it.
- To use gcc for the JIT as in standard Gambas, install it and set the environment variable `GB_JIT_CC=gcc`.
- To make this possible, the interpreter can load JIT code from memory, and the way it calls `setjmp()` was changed
  for TinyCC.
- The AppImage change needs a newer appimage-builder than 1.1.0: that version stops with `Wrong key 'comp'`.

Everything else is Gambas as its developers publish it.

## Kept in sync with Gambas

New versions of Gambas master are merged in, then the packages are built and tested again before they are published
here. The version shows the Gambas it is made from, for example: `3.22.99+git.20261223.d32c5365` is the Gambas commit `d32c5365`
of 23 December 2026.

**The changes are temporary.** They are meant for Gambas itself. As soon as Gambas includes one of them, it is no
longer a difference and disappears from the list above. When Gambas has them all, this build is the same as standard
Gambas.

## Install

The packages have the same names as the openSUSE build service packages of Gambas: adding this repository to a
system that has those upgrades them to this build.

```
sudo wget -O /etc/apt/trusted.gpg.d/gambas-westwood.asc https://justlostintime.github.io/gambas-westwood-ppa/KEY.gpg
echo 'deb https://justlostintime.github.io/gambas-westwood-ppa/noble ./' | sudo tee /etc/apt/sources.list.d/gambas-westwood.list
sudo apt update
sudo apt install gambas3
```

To make an AppImage with the Gambas IDE, use this as the Gambas repository in the packager:

```
https://justlostintime.github.io/gambas-westwood-ppa/noble ./
```

## Source and licenses

The source packages (`.dsc`, `.orig.tar.gz`, `.debian.tar.xz`) are beside the packages. The source is also in
[gambas-westwood](https://gitlab.com/justlostintime/gambas-westwood) on GitLab: branch `main` is this build, branch
`upstream` is the unchanged Gambas it is made from.

Gambas is GPL-2.0-or-later, TinyCC is LGPL-2.1-or-later.
