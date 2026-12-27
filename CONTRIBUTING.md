# Contributing to Strobe

Thanks for helping improve Strobe. This guide covers the smallest local setup needed to make a change and run the repository checks. The [README](README.md) remains the source for the simulator's full feature and usage guide.

## Prerequisites

- Rust and Cargo with support for the 2024 edition
- A working C toolchain supported by Rust on your platform
- Bash
- Icarus Verilog, which provides both `iverilog` and `vvp` for the Verilog regression suite
- Python 3 if you want to serve the browser UI locally

The WebAssembly build also requires `wasm-pack`. Install it if you need to regenerate `web/pkg` or verify the browser bundle after changing the Rust core.

## Local setup

Clone the repository and enter its directory.

```bash
git clone https://github.com/SickleFire/strobe.git
cd strobe
```

Run the Rust unit tests before making a change.

```bash
cargo test
```

Run the standard-library Verilog tests from the repository root.

```bash
bash tests/run.sh
```

The script checks for both `iverilog` and `vvp` before compiling each testbench. If either command is missing, install Icarus Verilog and run the command again.

To exercise the browser UI, build the Rust WebAssembly package and serve the repository over HTTP. The UI loads the generated module and standard library at runtime, so opening `index.html` directly with `file://` is not sufficient.

```bash
wasm-pack build --target web --out-dir web/pkg
python3 -m http.server 8000
```

Open `http://localhost:8000` in a browser. See the README for the editor, simulation, waveform, module, import, export, and testbench workflows.

## Where changes live

- `src/lib.rs` and `src/wasm.rs` contain the Rust simulation core and its WebAssembly wrapper.
- The browser editor and supporting runtime modules live under `web/`.
- `tests/` contains the standard-library Verilog modules and `tb.v` testbenches exercised by `tests/run.sh`.
- `web/pkg/` is generated output. Regenerate it only when a change requires an updated WebAssembly bundle.

## Pull-request checklist

Before opening a pull request:

- [ ] Run `cargo test`.
- [ ] Run `bash tests/run.sh` when Icarus Verilog is available.
- [ ] Test browser changes through the local HTTP server.
- [ ] Keep generated WebAssembly output in sync when the Rust API changes.
- [ ] Explain the user-visible behavior and the checks you ran in the PR body.
- [ ] Keep the change focused and update the README only when the user-facing usage guide itself changes.
