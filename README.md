# nix-pklx

<!-- simit:badges:start -->

[![CI](https://img.shields.io/badge/CI-managed-2088ff)](.github/workflows/ci.yaml) [![Nix](https://img.shields.io/badge/Nix-drift-5277c3)](flake.nix) [![docs](https://img.shields.io/badge/docs-enabled-6f42c1)](docs) [![crates.io](https://img.shields.io/badge/crates.io-publishable-f46623)](https://crates.io/crates/pklx)

<!-- simit:badges:end -->

**pklx** is a pure-Rust bridge between Apple's [Pkl](https://pkl-lang.org/) and
[Nix](https://nixos.org/). It evaluates `.pkl` files via
[`pklr`](https://github.com/jdx/pklr) and emits native Nix expressions without a
JSON intermediate or an external Pkl binary.

## Features

- Preserve class names as `__pkl_class` metadata.
- Generate NixOS module skeletons with `--module`.
- Evaluate Pkl at Nix build time with `importPkl`, render Nix values as
  Pkl with `toPkl`, or consume Pkl values in Nix with `fromPkl`.

## CLI Usage

```bash
# Evaluate a .pkl file to Nix
pklx eval config.pkl

# Wrap output in a NixOS module skeleton
pklx eval --module config.pkl

# Write to a file
pklx eval config.pkl -o config.nix

# Convert a Nix expression to Pkl syntax
pklx to-pkl '{"host": "example.com", "port": 443}'
```

## Nix Library Usage

```nix
{
  inputs.nix-pklx.url = "git+https://github.com/caniko/nix-pklx.git";
  # ...
  outputs = { nix-pklx, ... }: {
    nixosConfigurations.myhost = nixpkgs.lib.nixosSystem {
      modules = [
        ({ pkgs, ... }: {
          imports = [
            (nix-pklx.lib.${pkgs.stdenv.hostPlatform.system}.importPkl ./config.pkl)
          ];
        })
      ];
    };
  };
}
```

## Migrating to 0.2

Pklx 0.2.1 requires and re-exports Pklr 5.2 or later in 5.x. Rust 1.88 remains
the minimum. Async evaluation functions are unchanged; synchronous Pklr work
runs on Tokio's blocking pool. Local imports, HTTP rewrites, package ZIPs,
class metadata, data-only output, and typed deserialization still work.

For custom HTTP configuration, replace `EvalOptions.client` and
`pklx::pklr::reqwest` with `EvalOptions.agent` and `pklx::pklr::ureq`:

```rust
let options = pklx::pklr::EvalOptions {
    agent: Some(pklx::pklr::ureq::Agent::new_with_defaults()),
    ..Default::default()
};
```

If you construct raw Pklr values, migrate to Pklr's shared types: use `.into()`
for strings and lists, and `pklx::pklr::value::ObjectMap` for object members.
Read class metadata with `ObjectSource::type_name()`.

## License

MIT OR Apache-2.0
