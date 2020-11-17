### OVM/chain
For the specific storage information of the two chains, you can view the source code: [OVM_CanonicalTransactionChain.sol](https://github.com/silesiacoin/optimism-contracts-v2/blob/main/contracts/optimistic-ethereum/OVM/chain/OVM_CanonicalTransactionChain.sol) and [OVM_StateCommitmentChain.sol](https://github.com/silesiacoin/optimism-contracts-v2/blob/main/contracts/optimistic-ethereum/OVM/chain/OVM_StateCommitmentChain.sol).

### OVM/execute
Execute is the core logic executed by OVM in EVM, including ExecuteManager , StateManager and SafetyChecker . The corresponding source codes are: OVM_ExecutionManager.sol, OVM_SafetyChecker.sol and OVM_StateManager.sol.

### OVM/verification
Verification is the business logic called by OVM. In Layer 1, OVM execution is only needed to determine whether a transaction is executed correctly during verification. The verification logic includes BondManager (mortgage management), StateTransitioner (state transition management) and FraudVerifier (error state verification logic). FraudVerifier logic is the core logic. The logic call relationship of the entire verification process is as follows:

![](https://img.chainnews.com/material/images/953488538df73ca4900f31c2d6b6777e.jpg-article)

By calling the initializeFraudVerification function, Layer 1 starts to verify whether the status of a certain transaction is correct. StateTransitioner prepares the world state before the transaction and the intermediate state storage of the transaction execution. After the world state is ready (proveContractState/proveStorageSlot), execute the transaction and update the state by calling the run function of ExecutionManager. The updated state generates the world state through the completeTransition function of StateTransitioner. The generated world state is compared with the submitted world state. If it is inconsistent, the node that previously submitted the world state will be punished by BondManager.

