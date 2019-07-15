The Atomic Loans Oracle Contracts are used as a price feed for the [Atomic Loans Eth Contracts](https://github.com/AtomicLoans/atomicloans-eth-contracts) 

The oracles have 10 price feeds

5 using Chainlink
* [BlockchainInfo](https://github.com/AtomicLoans/atomicloans-oracle-contracts/blob/master/contracts/chainlink/BlockchainInfo.sol)
* [CoinMarketCap](https://github.com/AtomicLoans/atomicloans-oracle-contracts/blob/master/contracts/chainlink/CoinMarketCap.sol)
* [CryptoCompare](https://github.com/AtomicLoans/atomicloans-oracle-contracts/blob/master/contracts/chainlink/CryptoCompare.sol)
* [Gemini](https://github.com/AtomicLoans/atomicloans-oracle-contracts/blob/master/contracts/chainlink/Gemini.sol)
* [SoChain](https://github.com/AtomicLoans/atomicloans-oracle-contracts/blob/master/contracts/chainlink/SoChain.sol)

5 using Oraclize
* [Bitstamp](https://github.com/AtomicLoans/atomicloans-oracle-contracts/blob/master/contracts/oraclize/Bitstamp.sol)
* [Coinbase](https://github.com/AtomicLoans/atomicloans-oracle-contracts/blob/master/contracts/oraclize/Coinbase.sol)
* [Coinpaprika](https://github.com/AtomicLoans/atomicloans-oracle-contracts/blob/master/contracts/oraclize/Coinpaprika.sol)
* [CryptoWatch](https://github.com/AtomicLoans/atomicloans-oracle-contracts/blob/master/contracts/oraclize/CryptoWatch.sol)
* [Kraken](https://github.com/AtomicLoans/atomicloans-oracle-contracts/blob/master/contracts/oraclize/Kraken.sol)

The premise of the oracles, is to allow for any party to update the oracles by calling `pack(uint128 pmt_, ERC20 tok_)` while specifying the amount you're willing to pay to Chainlink/Oraclize, and the stablecoin you'd like to be repaid in. 

The `Medianizer` contract has the `values` of all the oracle contract addresses. The purpose of this contract is to `calculate` the median `val` of all the `oracles` when `poke` is called. 