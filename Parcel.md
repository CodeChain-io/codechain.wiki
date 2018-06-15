# Parcel

A parcel is a group of transactions. Only a platform account can generate a parcel. The parcel generator pays the transaction fees.

The nonce must be identical with the sender’s account nonce. The account nonce will be increased by 1 after a parcel is added to the block. The amount fee is deducted from the sender account’s balance. A parcel will not be included if the nonce of the account doesn’t match or the balance of the account is less than the fee.

A parcel expires if a block is validated after the parcel's set expiration time. In addition, parcels can also have lock times. A block's current timestamp must be later than the parcel's lock time for the parcel to be included in the block.

```rust
struct Parcel {
    version: u64,
    expiration_time: Option<Timestamp>,
    nonce: U256,
    fee: U256,
    transactions: Vec<Transaction>,
    network_id: u64,
}

enum Transaction {
    Payment { …, },
    SetRegularKey { …, },
    AssetMint { …, },
    AssetTransfer { …, },
}
```

# Transaction

## Payment

`Payment` transaction sends `value` amount of CCC to the address.

```rust
Payment {
    sender: Address,
    receiver: Address,
    value: U256,
}
```

## SetRegularKey

`SetRegularKey` transaction sets the regular key of the parcel sender. It overwrites the existing one if a key already exists.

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
    registrar: Option<Address>,
    nonce: u32,
    output: AssetMintOutput
}

struct AssetMintOutput {
    lock_script_hash: H256,
    parameters: Vec<Bytes>,
    amount: u64,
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
    prev_out: AssetOutPoint,
    lock_script: Script,
    unlock_script: Script,
}
struct AssetOutPoint {
    transaction_hash: H256,
    index: usize,
    asset_type: H256,
    amount: u64,
}
struct AssetTransferOutput {
    lock_script_hash: H256,
    parameters: Vec<Bytes>,
    asset_type: H256,
    amount: u64,
}
```



