Currencyinfo saves all the rates in the following format: `coin/$base_coin`. The default base coin is USD:

```jsonc
{
  "success": true,
  "date": 1718834935308,
  "result": {
    "ADM/USD": 0.03006385
  }
}
```

If you want to add base coins to return rates against, you can add them in `base_coins`:

```jsonc
{
  "base_coins": ["RUB", "EUR", "CNY", "JPY", "BTC", "ETH", "KRW"]
}
```

```jsonc
{
  "success": true,
  "date": 1718836186142,
  "result": {
    "ADM/USD": 0.03003,
    "ADM/RUB": 2.674591920068,
    "ADM/EUR": 0.032255798757,
    "ADM/CNY": 0.003913401543,
    "ADM/JPY": 0.000150332242
  }
}
```