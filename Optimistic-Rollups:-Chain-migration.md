![](https://docs.google.com/drawings/d/e/2PACX-1vSYhALlE2n9A-yfEszIXDoChht13JFtFobTwF6-wv5IttxqfKDaE9n82BLNSVYonOtoZLNjFS37YVxw/pub?w=479&h=412)

In our opinion migration is possible but it's difficult. It will take some time to integrate (blockchain will stop for a moment or allow to produce empty blocks during migration/integration process).

### Environment

- We have fully working L1 testnet;
- There are many transactions ongoing on network and many contracts deployed;
- We decide to integrate with OVM L2 network from block #1000;
- Block #999 is the latest block with EVM only;

### Integration with Optimistic Rollups (L2 and OVM)

- Optimistic rollup contracts must be deployed to L1 network (we must know contracts addresses);
- Chain state migration (Image no. 2) must be done before runing Optimistic Rollup;
- We must allow 0-999 chain to "integrate" with Optimistic Rollup (Image no. 1);

### Patterns for Blockchain Migration

https://www.researchgate.net/profile/Dilum_Bandara/publication/333600904_Patterns_for_Blockchain_Migration/links/5d12dc14458515c11cf8953f/Patterns-for-Blockchain-Migration.pdf

![](https://ibb.co/n1mZHxm)
__Source: https://www.researchgate.net/__