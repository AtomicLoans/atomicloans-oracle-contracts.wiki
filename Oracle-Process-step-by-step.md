Note: For the sake of this step by step, we'll assume that `tok` refers to the ERC20 Stablecoin chosen by the **updater** as a reward. We'll also assume that `pay` refers to the ERC20 used to provide payment to the oracle service. 

1. **Updater** calls ERC20 function `approve` for `pay` tokens on all oracles that use `pay` tokens as payment
```js
function approve(address,uint256)
```
2. **Updater** pays for update
```js
function pack(uint128,ERC20)
```
3. Either **Chainlink** calls **[cur](https://github.com/AtomicLoans/atomicloans-oracle-contracts/blob/master/contracts/chainlink/ChainLink.sol#L44)** to provide btc price and **[sup](https://github.com/AtomicLoans/atomicloans-oracle-contracts/blob/master/contracts/chainlink/ChainLink.sol#L51)** to get link price 

***

or
**Oraclize** calls **[__callback](https://github.com/AtomicLoans/atomicloans-oracle-contracts/blob/master/contracts/oraclize/Oraclize.sol#L46)** to provide btc price.  