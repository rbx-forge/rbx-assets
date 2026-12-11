# rbx-assets

This repository only holds the releases of **rbx-assets**, so that Rokit and mise can install it by name. The source code, the issues and the documentation live in [rbx-forge/kaji](https://github.com/rbx-forge/kaji/tree/main/tools/rbx-assets).

Documentation: <https://rbx-forge.github.io/kaji/rbx-assets/>

## Install

With [Rokit](https://github.com/rojo-rbx/rokit):

```sh
rokit add rbx-forge/rbx-assets
```

With [mise](https://mise.jdx.dev):

```sh
mise use --pin github:rbx-forge/rbx-assets
```

## Where the releases come from

Each release here is a copy of the release `rbx-assets-vX.Y.Z` of rbx-forge/kaji, with the same archives, made by kaji's release workflow. Check an archive with:

```sh
gh attestation verify rbx-assets-v0.0.0-x86_64-pc-windows-msvc.zip --repo rbx-forge/kaji
```

Report bugs and ask questions in [kaji's issues](https://github.com/rbx-forge/kaji/issues), with `rbx-assets:` at the start of the title.
