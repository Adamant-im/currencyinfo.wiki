## Algorithm

In cases of significant data differences, Currencyinfo selects accurate rates using the following algorithm:

#### Breaking Down Rates into Groups

  The app begins by categorizing the received rates into distinct groups, ensuring that the difference between the lowest and highest values (rates) within each group does not exceed the specified `rateDifferencePercentThreshold`. This helps identify rates that are within an acceptable range of deviation.

> [!NOTE]
> The same rates from the same source can be present in multiple groups simultaneously.
 
```mermaid
flowchart TD
    R2[0.025] --> Group2
    R1[0.02] --> Group2
    R3[0.03] --> Group1
    R4[0.031] --> Group1
    R5[0.04] --> Group3
    R6[0.044] --> Group3
    R7[0.05] --> Group3

    R2 --> Group1

    subgraph Group2["0.02-0.025"]
    end

    subgraph Group1["0.025-0.031"]
    end

    subgraph Group3["0.04-0.05"]
    end

    classDef green fill:#9EE09E,stroke:#4CAF50,color:#000000
    classDef red fill:#FFCDD2,stroke:#F44336,color:#000000

    class Group2,Group1,Group3 green

```

#### Choosing Authoritative Group

  Following the grouping process, Currencyinfo uses the `groupPercentage` parameter to determine the most authoritative group. To be considered authoritative, a group must have a higher weight than any other group by at least the specified percentage. This process ensures that the selected group is the one in which rates from sources are either more weighted or significantly outnumber those in other groups, thereby enhancing the reliability of the chosen group.

> [!TIP]
> If you want Currencyinfo to notify you about **any** singnificant changes, set `groupPercentage` to `100`.

#### Calculating the Final Rate

  Once the authoritative group is determined, Currencyinfo applies the selected strategy (such as `avg`, `min`, or `max`) exclusively to the rates within that group.

Example with custom weights and `avg` strategy:

```mermaid
  flowchart TD
    C((ADM/USD))
    C -->|"Coinmarketcap (Weight 50)"| D[0.02] --> Group2
    C -->|"Coingecko (Weight 10)"| F[0.025] --> Group2
    C -->|"CryptoCompare (Weight 20)"| E[0.03] --> Group1

    F --> Group1

    subgraph Group2["0.02-0.025 (Weight 60)"]
    G[0.02]
    H[0.025]
    end

    subgraph Group1["0.025-0.03 (Weight 30)"]
    K[0.025]
    L[0.03]
    end

    G --> R(avg: 0.0225)
    H --> R

    classDef green fill:#9EE09E,stroke:#4CAF50,color:#000000
    classDef red fill:#FFCDD2,stroke:#F44336,color:#000000

    class Group2 green
    class Group1 red
```

## Configuration

### Weighted Sources

In Currencyinfo, weights play a crucial role in determining the most appropriate group of rates to consider to have accurate rates. Each rate source is assigned a weight, which influences the selection of the group that best represents the accurate rate for a given pair.

For example, if we set higher weight for CurrencyApi, then Currencyinfo will prioritize groups containing its rates over others:

```json5
{ // config.jsonc
  "currency_api": {
    // ...
    "weight": 20
  }
}
```

If you wish to select rates within the authoritative group based on their "weight", you can specify the strategy as follows:

```json5
{ // config.jsonc
  "strategy": "weight"
  // ...
}
```

### Prioritized Sources

If you want to use weights only for choosing the authoritative group and have a list of prioritized sources independently through `priorities`, you can use the `priority` strategy:

```json5
{ // config.jsonc
  "strategy": "priority",
  "priorities": [
    "CurrencyApi",
    "ExchangeRateHost",
    "MOEX",
    "Coinmarketcap",
    "CryptoCompare",
    "Coingecko"
  ],
  // ...
}
```

### Minimum number of sources

To avoid situations where there are too few sources to determine the accuracy of the rate, specify `minSources` in your settings. E.g., if you don't want a pair to be saved unless it has been fetched from at least 3 different sources and does not significantly differ between them:

```json5
{ // config.jsonc
  "minSources": 3,
  // ...
}
```

### Merge strategy

When multiple sources return different but close rates, we still have to decide which one to save. You can set `strategy` to one of the options to determinate merge strategy:

| Option     | Description                                                            |
|------------|------------------------------------------------------------------------|
| `avg`      | Saves the _average_ price from all the available sources.                |
| `min`      | Saves the _minimal_ price from the available sources.                    |
| `max`      | Opposite to `min`. Saves the _maximum_ price from the available sources. |
| `priority` | Saves the price from higher source in the `priorities` list.           |
| `weight`   | Saves the price from the source with highest `weight` value.           |

