# Parcel

The parcel is a group of transactions. Only the platform account can generate a parcel. The generator of parcel pays the fee of transactions.

The nonce must be same with sender’s account nonce. The account nonce will be increased by 1 after parcel is included to the block. The amount fee is taken from the sender account’s balance. Parcel will not be included if nonce of the account doesn’t match or balance of the account is less then fee.

A parcel is expired when its expiration time is before the most-recently validated block. It can’t be included in the block when its lock time is after block’s timestamp.

```rust
struct Parcel {
    version: u64,
    expiration_time: Option<Timestamp>,
    nonce: U256,
    fee: U256,
    transaction: Transaction,
    network_id: u64,
}

enum Action {
    Payment { …, },
    SetRegularKey { …, },
    AssetTransfer { …, },
    AssetMint { …, },
}
```

# Transaction

## Payment

`Payment` transaction sends amount of CCC to the address.

```rust
Payment {
    sender: Address,
    receiver: Address,
    value: U256,
}
```

## SetRegularKey

`SetRegularKey` transaction sets regular key of the parcel sender. It overwrites existing one if the key already exists.

```rust
SetRegularKey {
    address: Address,
    key: Public,
}
```

## AssetMint

```rust
AssetMint {
    metadata: String,
    script_hash: H256,
    parameters: Vec<Bytes>,
    amount: Option<u64>,
    registrar: Option<Address>,
    nonce: u32,
}
```

When an asset is marked as permissioned, `AssetTransfer` transactions must include the `registrar`'s signature.

## AssetTransfer

```rust
AssetTransfer {
    inputs: Vec<AssetTransferInput>,
    outputs: Vec<AssetTransferOutput>
}

struct AssetTransferInput {
    prev_out: AssetTransactionOutput,
    lock_script: Script,
    unlock_script: Script,
}
struct AssetTransactionOutput {
    transaction_hash: H256,
    index: usize,
    asset_type: H256,
    amount: U64,
}
struct AssetTransferOutput {
    script_hash: H256,
    parameters: Vec<Bytes>,
    asset_type: H256,
    amount: u64,
    nonce: u32,
}
```



