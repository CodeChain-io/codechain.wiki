# How to test

You can specify db path and port number using `--db-path` and `--port` command line options. Make sure they do not overlap when running multiple CodeChain instances on a single machine.

```
cargo run -- --no-jsonrpc --db-path db/path1 --port 3484
cargo run -- --no-jsonrpc --db-path db/path2 --port 3485 --bootstrap-addresses 127.0.0.1:3484
cargo run -- --no-jsonrpc --db-path db/path3 --port 3486 --bootstrap-addresses 127.0.0.1:3484
cargo run -- --no-jsonrpc --db-path db/path4 --port 3487 --bootstrap-addresses 127.0.0.1:3484
```