Though the node discovery is an indispensable part of a p2p network, node discovery protocol is not the part of a CodeChain base protocol. Instead of defining it as a base protocol, CodeChain defines it as an extension to make it replace and update easily. This kind of extension is called discovery protocol.

It is also possible to run without node discovery protocol. In this case, the server only tries to connect to fixed servers.

# Kademlia-discovery

Kademlia-discovery is one of the discovery protocol which CodeChain provides. This is a subset of kademlia DHT protocol.

## Node Identification

Kademlia-discovery protocol uses 256-bits to distinguish node. This 256-bits identification is called NodeId. There is no limitation on NodeId. But a CodeChain uses the hash of BLAKE2b with a random source to make them uniformly distributed.

## Xor Distance

Kademlia-discovery protocol uses xor distance. Xor distance is symmetric. In other words, the distance from node A to node B is the same with the distance from node B to node A. This property is important. Because when node A is one of the closest nodes of node B, node B also probably one of the closest nodes of node A. It reduces the load for managing networks.

## Message

Because CodeChain doesn’t need the feature about distributed storage, kademlia-discovery does not have `STORAGE` and `FIND_VALUE` messages. And there is no need to check heartbeat since CodeChain uses TCP. For this reason, CodeChain has only `FIND_NODE` and `NODE` message.

Every request has a message id. The corresponding response must epoch this id. The message id should not be reused until the response received or the session closed.
