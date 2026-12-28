# kompou-nix

An unofficial Nix package for the [Kompou CLI](https://github.com/cocotone/kompou).

## Usage

### Run directly

```sh
nix run github:kentaro-tools/kompou-nix -- --version
```

### Install into a profile

```sh
nix profile add github:kentaro-tools/kompou-nix
```

### Add to your own flake

```nix
inputs.kompou.url = "github:kentaro-tools/kompou-nix";
```

Use `kompou.packages.${system}.default` in your development shell.

## Supported platforms

| Platform | Architecture |
|----------|--------------|
| macOS    | aarch64 |
| Linux    | x86_64, aarch64 |
