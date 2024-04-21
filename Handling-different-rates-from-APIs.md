Imagine you've got the following rates from different API sources for the ADM/USD pair:

```mermaid
flowchart TD
    C((ADM/USD))
    C -->|Coinmarketcap| D[0.02984]
    C -->|CryptoCompare| E[0.00067]
    C -->|Coingecko| F[0.02517]
    
    classDef green fill:#9EE09E,stroke:#4CAF50,color:#000000
    classDef red fill:#FFCDD2,stroke:#F44336,color:#000000

    class D,E,F green
    class E red
```

Notice the significant discrepancy in rates, particularly with the CryptoCompare source reporting substantially lower than others. How your application behaves will depend on its configuration and your expectations.

Let's break down some of the cases you might consider:

- **Most of the sources say it's `~0.2`, so the service should return `~0.2`!**

  If you'd like to save rates that align with most of the sources, you may want to set `groupPercentage` to 51% or higher:

  ```json
  {
    "groupPercentage": 51
  }
  ```

  In case of an equal distribution in weights for each source, this will lead to considering the right rate as the group with more than half of the sources.

- **I don't want to save any rate because `0.02984` and `0.02517` are too big of a difference...**

  f you believe that you need to lower the percentage difference in which the rates will be considered as close, you can set a lower threshold:

  ```json
  {
    "rateDifferencePercentThreshold": 10
  }
  ```

  Using a 10% threshold is going to lead to saving rates that are extremely close to each other, e.g., `0.2` and `0.21`

- **I trust CryptoCompare above all others.**

  When you value one of the sources much higher than others, you can set a higher weight to it:

  ```json
  {
    "cryptocompare": {
      "weight": 50
    },
    "coinmarketcap": {
      "weight": 10
    },
    "coingecko": {
      "weight": 10
    }
  }
  ```

  As you set a x5 weight to CryptoCompare, you will get rates only from it _when available_.

### Strategy

So, you decided to take rate either from Coinmarketcap or Coingecko. But which one? You can set `strategy` in the config to one of the following values:

- `min` - choose the lowest rate from the group (`0.02517` - Coingecko)
- `max` - choose the highest rate from the group (`0.02984` - Coinmarketcap)
- `avg` - calculate average rate from the group (`0.027505`)
- `priority` - take the source with higher priority in the config. E.g., to prefer Coingecko over Coinmarketcap:
  
   ```json
   {
     "priority": [
       "Coingecko",
       "Coinmarketcap"
     ]
   }
   ```
- `weight` - save the rate for the source with highest `weight`