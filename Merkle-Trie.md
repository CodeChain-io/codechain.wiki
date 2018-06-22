CodeChain uses Merkle Trie to hold the states with authentication.
It's a [Merkle tree](https://en.wikipedia.org/wiki/Merkle_tree), so the nodes have the [cryptographic hash](https://en.wikipedia.org/wiki/Cryptographic_hash_function) to check the integrity. The hash of the root is used to label the tree.

## Interface
### insert(key, value)
### get(key)
### contains(key)
### remove(key)

## Path
Codechain's Merkle Trie uses fixed-size path. To guarantee the size of a path, Codechain's Merkle Trie doesn't use the key as the path but uses the blake2b hash of key as the path.
```
path = blake2b(key, outlen = K)
```
### Prefix of Path
All node has the partial path as the first item. The partial path means the path from the parent to the current node. Because of the Branch Node, the partial path is set of nibbles. It means some partial path cannot be represented as bytes. This partial path with an odd number of nibbles is prefixed with `0b0001`. And the partial path with an even number of nibbles is prefixed with `0b00000000`.

## Nodes
Merkle Trie has two types of nodes, Branch Node and Leaf Node.

### Branch Node
A Branch Node is a node which has children but doesn't have the value. In Codechain's Merkle Trie, there can be 16 children at most. So branch node is represented as 17 elements tuple.

The child which has no child node is null.

| path | child 0 | child 1 | ... | child 14 | child 15 |

### Leaf Node
A Leaf node is a node which doesn't have the children but has the value. It is represented as 2-tuple in Codechain's Merkle Trie.

| path | value |

## Validity
CodeChain's Merkle Trie is valid when
1. All of the prefix of partial path is `0b00000000` or `0b0001`
1. All of the lengths of a full path to the leaf node is K.
1. There is no branch node which has no child.
1. There is no branch node which has only one child.