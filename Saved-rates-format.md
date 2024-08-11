Currencyinfo stores all rates in the format coin/base_coin, with `USD` as the default base coin:

```jsonc
{
  "success": true,
  "date": 1718834935308,
  "result": {
    "ADM/USD": 0.03006385
  }
}
```

By default, USD is the only base coin. To include additional base coins for rate comparisons, specify them in `base_coins`:

```jsonc
{
  "base_coins": ["RUB", "EUR", "CNY", "JPY", "BTC"]
}
```

With the added base coins, the response will include rates for each one:

```jsonc
{
  "success": true,
  "date": 1718836186142,
  "result": {
    "ADM/USD": 0.03003,
    "ADM/RUB": 2.674591920068,
    "ADM/EUR": 0.032255798757,
    "ADM/CNY": 0.003913401543,
    "ADM/BTC": 0.000001503322
  }
}
```

## Mapping

To standardize coin symbols across different sources, use the `mappings` property in the configuration:

```jsonc
{
  "mappings": {
    "CWIF": "$CWIF"
  }
}
```

The example above will replace every occurrence of the CWIF coin name with $CWIF.