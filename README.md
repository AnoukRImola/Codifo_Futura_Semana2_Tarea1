# Hello World Soroban Contract

A professional Soroban smart contract implementation featuring error handling, storage management, input validation, and access control.

## Features

- **Initialization**: One-time setup with admin assignment
- **Hello Function**: Greet users with name validation (1-32 characters)
- **Global Counter**: Tracks total number of greetings
- **User Storage**: Persists last greeting per user
- **Access Control**: Admin-only reset functionality
- **Comprehensive Tests**: 6 test cases covering success and error scenarios

## Project Structure

```
.
├── contracts
│   └── hello-world
│       ├── src
│       │   └── lib.rs          # Main contract implementation
│       └── Cargo.toml
├── Cargo.toml
└── README.md
```

## Prerequisites

- Rust toolchain
- Stellar CLI v23.x
- WebAssembly target: `rustup target add wasm32v1-none`

## Build

```bash
stellar contract build
```

The compiled WASM will be at `target/wasm32v1-none/release/hello_world.wasm`

## Test

```bash
cargo test
```

Expected output: `6 passed; 0 failed`

## Contract Functions

### `initialize(admin: Address)`
Sets up the contract with an admin. Can only be called once.

### `hello(usuario: Address, nombre: String) -> Symbol`
Records a greeting. Validates name length and increments counter.

### `get_contador() -> u32`
Returns total number of greetings.

### `get_ultimo_saludo(usuario: Address) -> Option<String>`
Returns last greeting for a specific user.

### `reset_contador(caller: Address)`
Resets counter to zero. Admin only.

## Error Codes

- `#1` - NombreVacio (Empty name)
- `#2` - NombreMuyLargo (Name too long)
- `#3` - NoAutorizado (Unauthorized)
- `#4` - NoInicializado (Already initialized)

## Implementation Notes

- Uses `String` type for name validation (not `Symbol`)
- Implements both Instance and Persistent storage
- TTL extension on each interaction
- Custom error handling with Result types

## Built With

- Soroban SDK v23.0.3
- Rust stable
