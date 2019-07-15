## Glossary

### `Medianizer`
```
Actions:

   compute         compute median of oracles
   poke            set vars based on compute result
   push            send reward funds to oracle contracts
   set             set oracle contract addresses
   setMax          set maximum reward for chainlink oracles


Getters:

   peak            check price and whether expired
   read            get price if not expired

Vars:

   has             is expired
   indexes         index of oracle contract address
   min             minimum number of non expired oracles to get price
   next            next oracle index
   on              oracle addresses set
   own             address that can setMax reward for chainlink oracles
   tokas           is ERC20 token approved
   val             current price of BTC in WAD
   values          address value of oracle index
```

### `Oracle`
```
Actions:

   pack            pay payment currency to update oracle
   push            send reward funds to oracle


Getters:

   peak            check price and whether expired
   read            price if not expired
   eval            payment currency price
   bill            minimum payment to update oracle

Vars:

   dis             disbursement amount before premium
   gain            disbursement amount in stablecoin WAD after premium
   lag             delay before oracle can be updated again
   lval            payment value
   med             medianizer contract
   medm            MakerDAO medianizer contract
   owed            address of latest oracle updater
   pmt             payment for updating oracle
   posted          `post` function called by oracle updating service
   tok             token to be rewarded with after successfully updating oracle
   told            `tell` function called by oracle updating service
   val             current price of BTC in WAD
   zzz             timestamp of oracle expiration


Constants:

   DELAY           minimum amount of time before another user can update the oracle
   prem            premium in rewards paid to oracle updaters
   turn            minimum price change in order to be rewarded

```
