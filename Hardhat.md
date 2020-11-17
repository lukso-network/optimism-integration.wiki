### Hardhat configs

Repository for our Hardhat: https://github.com/silesiacoin/hardhat

Hardhat `l14-testnet` config:

```
module.exports = {
  solidity: "0.7.3",
  networks: {
    hardhat: {
      forking: {
        url: "https://rpc.l14.lukso.network"
      },
    }
  }
};
```

**Known issues**

`Transaction gas price supplied is too low. There is another transaction with same nonce in the queue. Try increasing the gas price or incrementing the nonce.` comes from `https://github.com/ethereum-optimism/contracts-v2/blob/master/bin/deploy.js` deploy script and:
* suggestion is that there is some missing async/await;
* solution is to implement manual nonce increaser - not sure because Hardhat (builder) or truffle uses `auto` there;