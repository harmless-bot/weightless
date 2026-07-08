# Weightless

Memory-only payload loader written in Rust. Fetches remote executables over HTTP and maps them directly into virtual memory for execution without touching local disk storage.

## Features

- Remote binary acquisition over HTTP (`fetcher.rs`)
- Virtual memory allocation and direct execution (`mem_alloc.rs`, `executor.rs`)
- Command-line flag parsing (`cli.rs`)
- Python payload test server utility

## Tech Stack

- Rust
- Python (for test server)

## Project Structure

- `src/` - Core Rust loader implementation
- `payload_server/serve.py` - Local test server for serving binary payloads

## Installation

### Prerequisites

- Rust toolchain (cargo, rustc)

### Build

```bash
git clone https://github.com/harmless-bot/weightless.git
cd weightless
cargo build --release
```

## Usage

Start local test server and execute loader:

```bash
# Terminal 1: run payload host
python3 payload_server/serve.py

# Terminal 2: execute payload in memory
./target/release/weightless --url http://127.0.0.1:8000/payload.bin
```

## Contributing

Run `cargo clippy` and `cargo fmt` before submitting changes.

## License

MIT License.
