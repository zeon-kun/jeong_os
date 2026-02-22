# jeong_os

A minimal operating system kernel written in Rust, following the [Writing an OS in Rust](https://os.phil-opp.com/) blog series by Philipp Oppermann.

## Current Progress

Completed the **Bare Bones** section:

- **A Freestanding Rust Binary** - `#![no_std]` and `#![no_main]` setup with a custom target (`x86_64-unknown-none`)
- **A Minimal Rust Kernel** - VGA text buffer output, bootloader integration, and QEMU runner
- **VGA Text Mode** - Full VGA buffer driver with color support, `print!`/`println!` macros, and a global writer using `lazy_static` + `spin` mutex
- **Testing** - Custom test framework with serial port output, QEMU exit device for test reporting, and integration tests (`basic_boot`, `should_panic`)

## Prerequisites

- Rust nightly toolchain
- `bootimage` tool: `cargo install bootimage`
- QEMU: `qemu-system-x86_64`

## Build & Run

```bash
cargo build
cargo run
```

## Testing

```bash
cargo test
```

## Project Structure

```
src/
  main.rs        - Kernel entry point, prints "Hello World!"
  lib.rs         - Shared library: test runner, QEMU exit, Testable trait
  vga_buffer.rs  - VGA text mode driver with color and scrolling
  serial.rs      - Serial port output (UART 16550) for test diagnostics
tests/
  basic_boot.rs  - Basic boot integration test
  should_panic.rs - Should-panic integration test
jeong_os.json    - Custom x86_64 bare-metal target specification
```

## References

- [Writing an OS in Rust](https://os.phil-opp.com/) by Philipp Oppermann
