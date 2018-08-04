# CodeChain developers meeting

* Host: Kodebox
* Date: Wed July 25th, 2018
* Time: 19:00 - 21:00 KST
* Location: 17F, 364, Gangnam-daero, Gangnam-gu, Seoul, Korea
* Attendees: 15
  * Kwang Yul Seo (Kodebox), Seulgi Kim (Kodebox), Juhyung Park (Kodebox), JinGyeong Jeong (Kodebox), Gilyoung Kim (Kodebox), Seung Woo Kim (Kodebox), Geunwoo Kim (Kodebox), Dongjun Lee, Daehyun Paik, Geosung Lee, Ji Young Song (SKT), Tae Seung Hwang (SKT), Hyun Gyu Jang (SKT), Munsu Kim (SKT), Min June Kim (Spoqa)

## Minutes

### 1. Opening, welcome and roll call
  * Opening of the meeting (Kwang Yul Seo)
  * Introduction of new attendees

### 2. Presentations

* [CodeChain SDK](https://docs.google.com/presentation/d/1Joz_b1AcmDTfyitOdG0ol_3535m2ggwfNu5L6Uqx0-g/edit?usp=sharing) (JinGyeong Jeong)

JinGyeong Jeong explained the key concepts of CodeChain and showed how to use CodeChain JavaScript SDK with code examples.

* [Merkle Trie](https://docs.google.com/presentation/d/1lAFiD2XBAwJOymjAwt2d5dTE28-YuunkAZjtG9bUDSQ/edit?usp=sharing) (Geunwoo Kim)

Geunwoo Kim presented his recent work on [Merkle Trie](https://github.com/CodeChain-io/codechain/blob/master/spec/Merkle-Trie.md). He explained the key differences between CodeChain's Merkle Trie and Ethereum's Merkle Patricia Trie.

* [Stratum Protocols](https://docs.google.com/presentation/d/1oXj0NDdO6TZN9Cbfj6YvdDbxcxWdj3nqAbvjBL-lmg0/edit#slide=id.p) (Dongjun Lee)

Dongjun Lee gave a lightning talk on Stratum Protocol. He explained the motivation behind the Stratum protocol and showed how it has evolved from Bitcoin to Ethereum.

### 3. Discussions
 * Disable devel RPC methods by default for release build [#410](https://github.com/CodeChain-io/codechain/issues/410)
 * Why does CodeChain stratum protocol need subscribe/authorize methods? Need more investigation.

### 4. Code review
  * Add Stratum specification [#484](https://github.com/CodeChain-io/codechain/pull/484)
  * Add support for custom action [#483](https://github.com/CodeChain-io/codechain/pull/483)
  * Triehash & Triedb [#472](https://github.com/CodeChain-io/codechain/pull/472)

### 5. Adjournment