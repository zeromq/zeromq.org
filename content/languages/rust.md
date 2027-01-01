---
title: Rust
weight: 3
toc: true
---

## Zmq - bindings for the libzmq

| Github   | https://github.com/erickt/rust-zmq                      |
|----------|---------------------------------------------------------|
| Crate    | https://docs.rs/crate/zmq                               |
| Examples | https://github.com/erickt/rust-zmq/tree/master/examples |

### Installation

#### Via cargo add:
```bash
cargo add zmq
```

#### Via Cargo.toml file:
```toml
[dependencies]
zmq = "0.10.5"
```

## Zeromq - rust native WIP
**WARN**: not ready for production atm, check [README](https://github.com/zeromq/zmq.rs?tab=readme-ov-file#zmqrs---a-native-rust-implementation-of-zeromq)

| Github   | https://github.com/zeromq/zmq.rs                        |
|----------|---------------------------------------------------------|
| Crate    | https://crates.io/crates/zeromq                         |
| Examples | https://github.com/zeromq/zmq.rs/tree/master/examples   |

### Installation

#### Via cargo add:
```bash
cargo add zeromq
```

#### Via Cargo.toml file:
```toml
[dependencies]
zeromq = "0.3.5"
```

## bitcoin2050-zmtp - ZMTP 3.1 in Rust, without libzmq

Speaks the NULL mechanism only: no PLAIN and no CURVE.

| Github   | https://github.com/bitcoin-2050/zmtp                    |
|----------|---------------------------------------------------------|
| Crate    | https://crates.io/crates/bitcoin2050-zmtp               |
| Docs     | https://docs.rs/bitcoin2050-zmtp                        |

### Installation

#### Via cargo add:
```bash
cargo add bitcoin2050-zmtp
```

#### Via Cargo.toml file:
```toml
[dependencies]
bitcoin2050-zmtp = "1.0.0"
```
