The Atomic Loans Oracle Contracts are used as a price feed for the [Atomic Loans Eth Contracts](https://github.com/AtomicLoans/atomicloans-eth-contracts) 

The oracles have 10 price feeds

5 using Chainlink
* BlockchainInfo
* CoinMarketCap
* CryptoCompare
* Gemini
* SoChain

5 using Oraclize
* Bitstamp
* Coinbase
* Coinpaprika
* CryptoWatch
* Kraken

The premise of the oracles, is to allow for any party to update the oracles by calling `pack(uint128 pmt_, ERC20 tok_)` while specifying the amount you're willing to pay to Chainlink/Oraclize, and the stablecoin you'd like to be repaid in. 

The `Medianizer` contract has the `values` of all the oracle contract addresses. The purpose of this contract is to `calculate` the median `val` of all the `oracles` when `poke` is called. 