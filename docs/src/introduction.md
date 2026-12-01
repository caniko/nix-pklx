# nix-pklx

**nix-pklx** (pronounced "pkl-ex") is a pure-Rust bridge for bringing Apple's
[Pkl](https://pkl-lang.org/) configuration into [Nix](https://nixos.org/). Built
on [`pklr`](https://github.com/jdx/pklr), it evaluates `.pkl` files directly
into Nix expressions without a JSON intermediate or external Pkl binary.

## Features

Start with the [Quick Start](./getting-started/quick-start.md) to emit a Nix
expression or NixOS module skeleton. For class instances, `__pkl_class` records
the class name. From Nix, use `importPkl` to evaluate a Pkl file, `toPkl` to
render a Nix value as Pkl, and `fromPkl` to work with evaluated values.

## Project Status

Version 0.2.3 ships the Nix library and supports `package://` ZIP imports.
nix-pklx has no dedicated handling or regression tests for Pkl converters or
`output` blocks.
