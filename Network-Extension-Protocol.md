All p2p communications, including block propagation or consensus which are indispensable in a blockchain, are implemented in the extension.

* [[System Extension]]
* [[Operate Extension]]
* [[Key Share Extension]]
* Discovery
  * [[Kademlia Extension]]
* [[Block Synchronization Extension]]


# Transaction propagation

```
Name := “transaction-propagation”
Version := 0
Encrypt := never
Message
	<-> Transactions(tx_0, …)
This message MUST contain one or more items.
To avoid spamming, sender SHOULD NOT include transaction that is expected to be known by receiver.
```
