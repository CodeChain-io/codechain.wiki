# Design Goal
* **Consistency**: It is impossible to provide more than 2 out of 3 guarantees in distributed data systems: availability, consistency, and partition tolerance. CodeChain choose consistency over availability.
* **Accountability**:  Safety faults must be perfectly attributable.
* **Instant Finality**: Transactions are never reverted once they are included in the block.


# Terminology

* **Validator**: Block validation participant.
* **Proposer**: A block validation participant that is chosen to propose block in a consensus round.
* **Round**: Consensus round. A round starts with the proposer creating a block proposal and ends with a block commitment or round change.
* **Proposal**: New block generation proposal which is undergoing consensus processing.
* **Consensus proof**: The commitment signatures of a block that can prove the block has gone through the consensus process. Needs +2/3 signatures of validators.
