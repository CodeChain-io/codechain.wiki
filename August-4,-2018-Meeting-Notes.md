# CodeChain developers meeting

* Host: Kodebox
* Date: Wed July 25th, 2018
* Time: 19:00 - 21:00 KST
* Location: 17F, 364, Gangnam-daero, Gangnam-gu, Seoul, Korea
* Attendees: 14
  * Kwang Yul Seo (Kodebox), Seulgi Kim (Kodebox), Juhyung Park (Kodebox), Gilyoung Kim (Kodebox), Seung Woo Kim (Kodebox), Geunwoo Kim (Kodebox), Dongjun Lee, Geosung Lee, Ji Young Song (SKT), Min June Kim (Spoqa), Jeeyong Um, Swen Mun(Spoqa), SeongChan Lee, Jun Beom Lee

## Minutes

1. Opening, welcome and roll call
  * Opening of the meeting (Kwang Yul Seo)
  * Introduction of new attendees

2. CodeChain Weekly
Gilyoung Kim gave a presentation about CodeChain's updates that happened in the past week.
* [CodeChain Weekly](https://docs.google.com/presentation/d/1yghxgACHZ3zBU9Ai7wZzaZ9LubRzxNKxfSBFiJjMOqs/edit?usp=sharing)

3. Presentations

* [CodeChain SDK](https://docs.google.com/presentation/d/1Joz_b1AcmDTfyitOdG0ol_3535m2ggwfNu5L6Uqx0-g/edit?usp=sharing) (JinGyeong Jeong)

JinGyeong Jeong explained the key concepts of CodeChain and showed how to use CodeChain JavaScript SDK with code examples.

* [How To Add A New Parcel Action](https://docs.google.com/presentation/d/13uNLYgdTJiGICwVvfNRIcut2xYT-j7zgo55Q8P0lpw0/edit?usp=sharing) (Park Juhyung)
Park Juhyung introduced a new parcel action that can be used on CodeChain. As an example, he explained how to set a regular key.

Kwang Yul Seo presented the concept of tokens having ownership to other tokens. This is called [Composable Tokens](https://docs.google.com/presentation/d/1_TxUK6YdjysT9wrIrJ_eHVpbaRInE1kvQfzMVZHTn4Q/edit?usp=sharing).

Seulgi Kim compared and contrasted Storage State technologies amongst different blockchains, including Bitcoin, Ethereum, and even CodeChain.

3. Discussions
 * Discussed potential attack vectors of PoW.
 * How to improve manual involving Tendermint configuration.

4. Code review
  * Disable stratum when internal sealing is used [#538](https://github.com/CodeChain-io/codechain/pull/538)
  * Implement JSON RPC net_getPort [#536](https://github.com/CodeChain-io/codechain/pull/536)

5. Adjournment