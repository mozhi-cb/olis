# olis

A pure Mozhi terminal animation effects library. This repository starts from the official `mz` (Pure Mozhi package) scaffold provided by [mzimport](https://github.com/mozhi-cb/mzimport). The package is intended to grow into a reusable animation and terminal-effects library implemented in Mozhi.

## Status

Initial package scaffold. The current public functions are starter examples; terminal rendering and animation effects are not implemented yet.

## Install

```bash
mz i github:mozhi-cb/olis
```

## Usage

```mozhi
import olis

echo(olis.hello())
echo(olis.add(10, 20))
```

## Develop

```bash
mz test
mz run examples/demo.mz
```

## Layout

```text
olis/
├── mozhi.toml
├── src/
│   └── main.mz
├── tests/
│   └── basic.test.mz
├── examples/
│   └── demo.mz
├── CHANGELOG.md
└── README.md
```

## Release

1. Update the version in `mozhi.toml` and `CHANGELOG.md`.
2. Run tests with `mz test`.
3. Tag the release: `git tag v0.1.0 && git push origin v0.1.0`.
4. Consumers can install a tagged release with `mz i github:mozhi-cb/olis@v0.1.0`.

## Template source

Generated from the pure Mozhi `mz` package template in [mozhi-cb/mzimport](https://github.com/mozhi-cb/mzimport).
