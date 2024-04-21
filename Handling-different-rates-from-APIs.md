In cases of significant data differences, Currencyinfo selects accurate rates using the following algorithm:

- **Breaking Down Rates into Groups**

  The app begins by categorizing the received rates into distinct groups, ensuring that the difference between the lowest and highest values (rates) within each group does not exceed the specified `rateDifferencePercentThreshold`. This helps identify rates that are within an acceptable range of deviation.

  Note that the same rates from the same source can be present in multiple groups simultaneously.
 
- **Choosing Authoritative Group**

  Following the grouping process, Currencyinfo uses the `groupPercentage` parameter to determine the most authoritative group. To be considered authoritative, a group must have a higher weight than any other group by at least the specified percentage. This process ensures that the selected group is the one in which rates from sources are either more weighted or significantly outnumber those in other groups, thereby enhancing the reliability of the chosen group.

- **Calculating the Final Rate**

  Once the authoritative group is determined, Currencyinfo applies the selected strategy (such as averaging, selecting the minimum, or choosing the maximum rate) exclusively to the rates within that group.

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

    G --> R(avg: 0.225)
    H --> R

    classDef green fill:#9EE09E,stroke:#4CAF50,color:#000000
    classDef red fill:#FFCDD2,stroke:#F44336,color:#000000

    class Group2 green
    class Group1 red
```

