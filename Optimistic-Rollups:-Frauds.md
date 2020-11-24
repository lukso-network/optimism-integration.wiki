
## Technical knowledge

Cryptoeconomic Validity Game

At a high level the block submission & validity game is as follows:

* Aggregators post a security deposit to start producing blocks.
* Each block contains [access_list, transactions, post_state_root].
* All blocks are committed to a ROLLUP_CHAIN contract (L1) by a bonded aggregator on a first come first serve basis (or round robin if desired).
* Anyone may prove a block invalid, winning a portion of the aggregator’s security deposit.

To prove a block invalid you must prove one of the three following properties:

```
1. INVALID_BLOCK: The committed block is *invalid*. 
   This is calculated with `is_valid_transition(prev_state, block, witness) => boolean`
2. SKIPPED_VALID_BLOCK: The committed block "skipped" a valid block.
3. INVALID_PARENT: The committed block's parent is invalid.
```
![](https://miro.medium.com/max/4412/1*cv_RR7vxY0BW89QKr7mRsA.png)
_Source: https://medium.com/_


Currently, the challenge process of the world state must be completed within 7 days after the corresponding transaction:

```
    /// The dispute period
    uint256 public constant disputePeriodSeconds = 7 days;
```

from `contracts/optimistic-ethereum/OVM/verification/OVM_BondManager.sol`

Closer look on validators:

![](https://pbs.twimg.com/media/Eb7GWfXWoAAX-33.jpg)
_Source: https://gourmetcrypto.substack.com/_

### Fraud verification

OVM is the contract on L1 that is a virtual machine for L2 contracts, to verify state transitions. All L1 nodes compute calls to it, when any user proposes fraud. The "Optimistic" L2 chain has its own set of nodes, which may or may not be aggregators as well, and may or may not charge fees to include your L2 TX in a block.

![](https://miro.medium.com/max/1400/0*Zv3DvLclBtNtjg_Z.jpg)

_Source: https://medium.com/_

In case presented above, the optimistic execution scales because L2 transactions can be replayed on L1 — but only when necessary.

### Agregators

Aggregators are entities responsible for performing operations performed on the second layer. Then they group these transactions (hence the term rollup in the name), calculate their state checksum (merkle root) and send this state to the main chain, to the smart contract - possibility of questioning the correctness of the second layer states transmitted by aggregators. Anyone can do it.

- When this state goes to a smart contract, everyone has the opportunity to challenge it and send it correctly. If such a fraud report proves correct, then this condition is not recognized and the fraudulent aggregator is penalized with a loss of funds. He had to put these funds in a smart contract beforehand to be able to aggregate transactions on the second layer.

- Bonded aggregators bundle user-submitted transactions into rollup blocks on the sidechain. Users pay aggregators fees to submit their transactions and the new sidechain state root (AKA the optimistic rollup block) to the mainnet.

- Anyone can become an aggregator and begin to process rollup blocks by putting down a bond in the mainnet contract. Additionally, anyone can download the rollup blocks and earn a reward for proving a state transition is invalid. When a user successfully invalidates a block, they slash the aggregator’s bond and the bond of any aggregator who built on top of the invalid block. The challenger earns a portion of the slashed bonds.

### Fraud proof and L1

Only a single non-interactive fraud proof is needed to orphan any number of invalid optimistic rollup blocks (per side chain), making the system resilient to chain congestion. Caveat: as optimistic rollup uses fraud proofs, funds can still be stolen if the main chain is not censorship-resistant.

## Tokens

Each token that wants to use this chain deploys its own token bridge contract. This is registered on the POA side who treat balance made here as POA chain deposits. When optimistic rollups are ready to join they can update token bridges with their fraud proofs. This is opt in for the projects who now can choose when to use optimistic rollups. Once we enter phase 2 an optimistic token bridge is not secure. A super majority of the Authority can still make data un-available and steal from the token bridges. In this stage we replace some of the Authorities with optimistic rollups. This means that if an Authorities makes an illegal state transition its attestation can be undone. If a super majority of Authorities migrate to optimistic rollup then we can roll back illegal state transitions.