## Imports order

Group imports into 3 groups:

* System
* Other Package
* Self Package

```rust
use std::collections::HashSet;

use codechain_types::{Address, H256};
use crypto::BLAKE_NULL_RLP;
use rlp::{UntrustedRlp, RlpStream, Encodable, Decodable, DecoderError};
use triehash::ordered_trie_root;

use super::Bytes;
use super::codechain_machine::CodeChainMachine;
use super::engine::ConsensusEngine;
use super::error::Error;
use super::header::{Header, Seal};
use super::machine::{LiveBlock, Transactions};
use super::transaction::{UnverifiedTransaction, SignedTransaction, TransactionError};
```

## Rename codechain packages

Reduce `codechain_` prefix in package name to `c`.

```rust
extern crate codechain_crypto as ccrypto;
extern crate codechain_io as cio;
extern crate codechain_types as ctypes;
```

## Add unique prefix to common names when exporting symbols

For example, `kademlia` module exports `Config` and `Extension` as `KademliaConfig` and `KademliaExtension` respectively to avoid confusion.

```rust
pub use self::config::Config as KademliaConfig;
pub use self::extension::Extension as KademliaExtension;
```

# Formatting Tool

Make sure you run `rustfmt` before pushing changes to the repo. You need to install the nightly-2019-04-11 version of `rustfmt`.

```
rustup toolchain install nightly-2019-04-11
rustup component add rustfmt-preview --toolchain nightly-2019-04-11
```

To run `rustfmt`,

```sh
cargo +nightly-2019-04-11 fmt
```

### post-commit Git Hook

It's recommended to put the below script file to `.git/hooks/post-commit` or another hook(such as pre-push). It will let you know the breaking points without modifying any files.

```sh
#!/bin/sh
cargo +nightly-2019-04-11 fmt -- --check
```

# Linting tool
CodeChain uses [Clippy](https://github.com/rust-lang/rust-clippy) for lint.
```
rustup toolchain install nightly-2019-04-11
rustup component add clippy-preview --toolchain nightly-2019-04-11
cargo +nightly-2019-04-11 clippy --all --all-targets -- -D warnings
```