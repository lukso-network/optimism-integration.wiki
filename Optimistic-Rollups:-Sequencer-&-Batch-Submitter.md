### OVM Transaction Queue

![](https://gblobscdn.gitbook.com/assets%2F-M-hcSjbY__GABD7AAN6%2Fsync%2Fb5dd473d6e5a54de14ce3fdc795ab9ce6f009cff.png?alt=media)
_Source: https://docs.optimism.io/_

This is where the sequencer is allowed to post transactions which they recieved off chain to be applied to the rollup chain. Transactions can only be moved from the OVM Transaction Queue to the Canonical Transaction Chain if the transactions in the L1->L2 transaction queue are not older than some number of L1 blocks.

### Sequencer (Geth L2 node)

It looks like the `Sequencer` is a `Geth L2 node` while `ROLLUP_VERIFIER_ENABLE` is not set.

```
INFO [11-16|07:41:49.097] Ingesting transactions from L1           count=0
INFO [11-16|07:41:49.098] Sequencer Ingest Queue Status            syncing=false tip-height=42
DEBUG[11-16|07:41:59.661] Served rollup_getInfo                    conn=172.21.0.5:48970 reqid=75 t=89.136µs
DEBUG[11-16|07:41:59.698] Served eth_blockNumber                   conn=172.21.0.5:48976 reqid=76 t=37.69µs
DEBUG[11-16|07:41:59.699] Served eth_chainId                       conn=172.21.0.5:48978 reqid=77 t=25.656µs
DEBUG[11-16|07:42:01.466] Current full block not old enough        number=0 hash=f07849…7c07aa delay=90000
```

### Batch Submitter (node.js service)

Repo:
https://github.com/ethereum-optimism/optimism-monorepo

File path:
optimism-monorepo/packages/batch-submitter/exec/run-batch-submitter.js

Contains an executable batch submitter service which watches L1 and a local L2 node and submits batches to the `CanonicalTransactionChain` & `StateCommitmentChain` based on its local information.

```
const requiredEnvVars = {
    SEQUENCER_PRIVATE_KEY: 'SEQUENCER_PRIVATE_KEY',
    L1_NODE_WEB3_URL: 'L1_NODE_WEB3_URL',
    L2_NODE_WEB3_URL: 'L2_NODE_WEB3_URL',
    MIN_TX_SIZE: 'MIN_TX_SIZE',
    MAX_TX_SIZE: 'MAX_TX_SIZE',
    MAX_BATCH_SIZE: 'MAX_BATCH_SIZE',
    POLL_INTERVAL: 'POLL_INTERVAL',
    NUM_CONFIRMATIONS: 'NUM_CONFIRMATIONS',
    FINALITY_CONFIRMATIONS: 'FINALITY_CONFIRMATIONS',
    RUN_TX_BATCH_SUBMITTER: 'RUN_TX_BATCH_SUBMITTER',
    RUN_STATE_BATCH_SUBMITTER: 'RUN_STATE_BATCH_SUBMITTER',
};
```

After `ROLLUP_VERIFIER_ENABLE=true`:

```
batch_submitter_1  | 2020-11-30T13:21:05.853Z error:oe:batch-submitter:tx-chain Verifier mode enabled! Batch submitter only compatible with sequencer mode
optimism-integration_batch_submitter_1 exited with code 1
```