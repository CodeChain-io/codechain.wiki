[JSON-RPC 2.0](http://www.jsonrpc.org/specification)

# CLI options for JSON-RPC

 * `--no-jsonrpc`
   > Do not run jsonrpc.
 * `--jsonrpc-port <PORT>`
   > Listen for rpc connections on PORT. [default: 8080]

In the current version, it's only supported through HTTP.

# List of methods

 * ping
 * (Not implemented) version
 * (Not implemented) syncStatus
***
 * [chain_getBlockNumber](#chain_getblocknumber)
 * [chain_getBlockHash](#chain_getblockhash)
 * chain_getBlockByHash
 * (Not implemented) chain_getBlockByNumber
 * chain_sendSignedParcel
 * chain_getParcel
 * chain_getParcelInvoices
 * chain_getTransactionInvoice
 * chain_getAssetScheme
 * chain_getAsset
 * chain_getNonce
 * chain_getBalance
***
 * (Not implemented) net_peerCount
 * (Not implemented) net_id
 * (Not implemented) net_addNode
 * (Not implemented) net_removeNode
***
 * devel_getStateTrieKeys
 * devel_getStateTrieValue


# Specification

## chain_getBlockNumber
Gets number of best block.

Params: No parameters needed

Return Type: `number`

Request Example
```
  curl \
    -H 'Content-Type: application/json' \
    -d '{"jsonrpc": "2.0", "method": "chain_getBlockNumber", "params": [], "id": null}' \
    localhost:8080
```

Response Example
```
{"jsonrpc":"2.0","result":1,"id":null}
```

## chain_getBlockHash
Description: Gets block hash of given block number

Params: `number`

Return Type: `string`

Request Example:
```
  curl \
    -H 'Content-Type: application/json' \
    -d '{"jsonrpc": "2.0", "method": "chain_getBlockHash", "params": [1], "id": null}' \
    localhost:8080
```

Response Example
```
{"jsonrpc":"2.0","result":"0x56642f04d519ae3262c7ba6facf1c5b11450ebaeb7955337cfbc45420d573077","id":null}
```

## chain_getBlockByHash
Description: `TBA`

Params: `TBA`

Return Type: `TBA`

Example: `TBA`

## chain_sendSignedParcel
Description: `TBA`

Params: `TBA`

Return Type: `TBA`

Example: `TBA`

## chain_getParcel
Description: `TBA`

Params: `TBA`

Return Type: `TBA`

Example: `TBA`

## chain_getAssetScheme
Description: `TBA`

Params: `TBA`

Return Type: `TBA`

Example: `TBA`

## chain_getAsset
Description: `TBA`

Params: `TBA`

Return Type: `TBA`

Example: `TBA`

## chain_getNonce
Description: `TBA`

Params: `TBA`

Return Type: `TBA`

Example: `TBA`

## chain_getBalance
Description: `TBA`

Params: `TBA`

Return Type: `TBA`

Example: `TBA`
