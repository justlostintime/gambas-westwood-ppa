# gambas-westwood packages

Gambas packages for Ubuntu 24.04 (noble) and systems based on it, amd64: Gambas master with a JIT that compiles
in-process with TinyCC (libtcc), so they need no C compiler. They have the same names as the openSUSE build
service packages of Gambas: adding this repository to a system that has those upgrades them to this build.

```
https://justlostintime.github.io/gambas-westwood-ppa/noble ./
```

The index is signed with the key in `KEY.gpg`.

The source packages (`.dsc`, `.orig.tar.gz`, `.debian.tar.xz`) are beside the packages. The source is also in
https://gitlab.com/justlostintime/gambas-westwood, in the `main` branch under the tag of the version.
Gambas is GPL-2.0-or-later, TinyCC is LGPL-2.1-or-later.
