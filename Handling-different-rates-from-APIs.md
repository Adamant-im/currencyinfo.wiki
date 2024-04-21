```mermaid
flowchart TD
    C((ADM/USD))
    C -->|Coinmarketcap| D[0.02984]
    C -->|CryptoCompare| E[0.00067]
    C -->|Coingecko| F[0.02997]
    
    classDef green fill:#9EE09E,stroke:#4CAF50,color:#000000
    classDef red fill:#FFCDD2,stroke:#F44336,color:#000000

    class D,E,F green
    class E red
```