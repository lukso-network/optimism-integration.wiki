### Fraud verification

OVM is the contract on L1 that is a virtual machine for L2 contracts, to verify state transitions. All L1 nodes compute calls to it, when any user proposes fraud. The "Optimistic" L2 chain has its own set of nodes, which may or may not be aggregators as well, and may or may not charge fees to include your L2 TX in a block.


![](https://miro.medium.com/max/1400/0*Zv3DvLclBtNtjg_Z.jpg)


In case presented above, the optimistic execution scales because L2 transactions can be replayed on L1 — but only when necessary.

### L1 Network

From research I've figured out that OVM is written in solidity (which is trivial) . It's a smart contract that is a virtual machine for transpiled smart contracts.