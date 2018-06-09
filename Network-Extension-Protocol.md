All p2p communications, including block propagation or consensus which are indispensable in a blockchain, are implemented in the extension.

# System

```
Name := “system”
Version := 0
Encrypt := optional
Indispensable := true
Privileged := true
Message
	-> AddBlackList(admin’s-signature)
```

# Operate

```
Name := “operate”
Version := 0
Encrypt := optional
Indispensable := true
Message
	-> Ping
	<- Pong
	-> AskAvailableExtensions
	<- Extension([extension-name . extension-version]*)
```

# Key Share

```
Name := “key-share”
Version := 0
Encrypt := mandatory
Indispensable := false
Privileged := true
Message
-> KeyShare(request_ip, request_port, target_ip, target_port, secret)
<- Shared
```

# Discovery

## Kademlia

```
Name := “kademlia-discovery”
Version := 0
Encrypt := optional
Message
-> FindNode(id, sender, target, limit)
<- Nodes(id, Contacts)

id:= u64
sender := NodeId
target := NodeId
limit := u64
Contacts := Contact
	| Contact . Contacts
Contact := NodeId . SocketAddr
```

# Block Synchronization

```
Name := “block-sync”
Version := 0
Encrypt := never
Message :=
  <-> (message_id . special_message)
| <-  (message_id . request_id . request_content)
| ->  (message_id . response_id . response_content)
```

* Every message has `message_id`, which is message type identifier. Identifier of each message can be found in message description.
* Every request and response message has request/response id. Response for certain message MUST have same id as request.

## Special messages

```
Status
Identifier: 0x01
Content: (total_score, best_hash, genesis_hash)
Description: Send current chain status to peer
Restriction: None
```

## Request messages

```
GetHeaders
Identifier: 0x02
Content: (start_number, max_count)
Description: Request at most max_count headers, starting from start_number.
Restriction: None
```

```
GetBodies
Identifier: 0x04
Content: (hash_0, …)
Description: Request corresponding bodies for each hashes.
Restriction:
MUST include at least one item
```

```
GetStateHead
Identifier: 0x06
Content: (block_hash)
Description: Request corresponding state head for block of block_hash.
Restriction:
Block number of requested block MUST be multiple of 214.
```

```
GetStateChunk
Identifier: 0x08
Content: (block_hash, tree_root)
Description: Request entire subtree starting from tree_root.
Restriction:
Block number of requested block MUST be multiple of 214.
tree_root MUST be included in requested block’s state trie.
Depth of tree_root inside state trie MUST be equal to 2. (Depth of state root is 0)
```

## Response messages

```
Headers
Identifier: 0x03
Content: (header_0, …)
Description: Response to GetHeaders message. This response MAY contain less number of content than requested if sender has no corresponding items.
Restriction:
Headers SHOULD be sorted by block number in ascending order.
Headers included in message MUST be continuous. I.e. All parent of headers except MUST exist in message except first one.
Lowest block number in the list MUST be equal to start_number in request.
```

```
Bodies
Identifier: 0x05
Content: (body_0, …)
Description: Response to GetBodies message.
Restriction:
Number and order of bodies included in this message MUST be equal to request information.
If sender doesn’t have body for requested hash, corresponding body value MUST be [], not omitted.
If received body is zero-length array, it means either body value is [], or sender doesn’t have body for requested hash
```

```
StateHead
Identifier: 0x07
Content: compressed((key_0, value_0), …) | []
Description: Response to GetStateHead message. Key and value included in this messages are raw value stored in state trie. Snappy algorithm is used for compression of content.
Restriction:
State root of requested block MUST be included
For all nodes with depth of less than 2 included in this message, all of its child MUST also be included.
Content MUST be empty array if sender didn’t have requested data
```

```
StateChunk
Identifier: 0x09
Content: compressed((key_0, value_0), …) | []
Description: Response to GetStateChunk message. Details of message is same as StateHead message.
Restriction:
Node corresponding to tree_root in request MUST be included
Every nodes included in message MUST have all of its child in same message.
Content MUST be empty array if sender didn’t have requested data
```

## Transaction propagation

```
Name := “transaction-propagation”
Version := 0
Encrypt := never
Message
	<-> Transactions(tx_0, …)
This message MUST contain one or more items.
To avoid spamming, sender SHOULD NOT include transaction that is expected to be known by receiver.
```
