# setup-rust

A GitHub composite action that installs a Rust toolchain, configures dependency caching, and optionally sets up Zig and cargo-lambda for AWS Lambda builds.

## Usage

```yaml
- uses: gustavohenriquealves/setup-rust-action@main
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `toolchain` | Rust toolchain to install (`stable`, `nightly`, or a specific version) | No | `stable` |
| `components` | Comma-separated list of components to install | No | `rustfmt, clippy` |
| `lambda` | Install Zig and cargo-lambda for cross-compiling Lambda functions | No | `false` |

## Examples

### Basic usage

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: gustavohenriquealves/setup-rust-action@main
  - run: cargo build --release
```

### Nightly toolchain with specific components

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: gustavohenriquealves/setup-rust-action@main
    with:
      toolchain: nightly
      components: rustfmt, clippy, miri
  - run: cargo +nightly build
```

### Lambda builds

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: gustavohenriquealves/setup-rust-action@main
    with:
      lambda: "true"
  - run: cargo lambda build --release
```

## What it does

1. Installs the Rust toolchain via [dtolnay/rust-toolchain](https://github.com/dtolnay/rust-toolchain)
2. Caches Rust dependencies via [Swatinem/rust-cache](https://github.com/Swatinem/rust-cache)
3. *(Optional)* Installs Zig 0.14.1 via [mlugg/setup-zig](https://github.com/mlugg/setup-zig)
4. *(Optional)* Installs cargo-lambda via [zerj9/setup-cargo-lambda](https://github.com/zerj9/setup-cargo-lambda)
