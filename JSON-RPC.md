In the current version, only HTTP supported through --rpc

# CLI options for JSON-RPC

 * `--no-jsonrpc`
   > Do not run jsonrpc.
 * `--jsonrpc-port <PORT>`
   > Listen for rpc connections on PORT. [default: 8080]

# List of methods

 * ping
 * (Not implemented) version
 * (Not implemented) syncStatus

 * chain_getBlockNumber
 * chain_getBlockHash
 * chain_getBlockByHash
 * ~~chain_getBlockByNumber~~
 * chain_sendSignedParcel
 * chain_getParcel
 * chain_getParcelInvoices
 * chain_getTransactionInvoice
 * chain_getAssetScheme
 * chain_getAsset
 * chain_getNonce
 * chain_getBalance

 * (Not implemented) net_peerCount
 * (Not implemented) net_id
 * (Not implemented) add_node
 * (Not implemented) remove_node

 * devel_getStateTrieKeys
 * devel_getStateTrieValue



