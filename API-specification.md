## `/get`

Allows to fetch the latest available rates: all of them, or the specific ones.

- **Request**

  ```
  http://ip:port/get[?coin=list]
  ```

  `coin` — optional parameter, allowing to provide only specific tickers list, comma-separated.

- **Response**

  ```ts
  {
    success: boolean,
    date: number, // Unix timestamp of the server time in seconds
    last_updated: number, // Unix timestamp of the last tickers update
    version: string, // InfoService version
    result: {
      PAIR1: number,
      // ...
      PAIR_N: number
    }
  }
  ```

- **Examples**

  To get all latest available tickers for ADM and CNY:

  ```
  http://localhost:36668/get?coin=ADM,CNY
  ```

  ```jsonc
  {
    "success": true,
    "date": 1551646782431,
    "last_updated": 1557521811231,
    "version": "4.0.0",
    "result": {
      "ADM/JPY": 0.01509405,
      "ADM/BTC": 0.00000353,
      "CNY/RUB": 9.8435,
      // ...
      "USD/CNY": 6.69154772,
      "BTC/CNY": 25792.65683239,
    },
  }
  ```

  To get the latest available tickers for all the available coins:

  ```
  http://localhost:36668/get
  ```

  ```jsonc
  {
    "success": true,
    "date": 1551646782431,
    "last_updated": 1557521811231,
    "version": "4.0.0",
    "result": {
      "USD/RUB": 65.86825,
      "RUB/USD": 0.01518182,
      // ...
      "AT/ETH": 0.00002025,
      "TUSD/ETH": 0.00761325,
    },
  }
  ```

## `/getHistory`

Retrieves historical rates from the database.

- **Request**

  ```
  http://ip:port/getHistory?params
  ```

  You must specify params, at least one parameter is necessary:

  - `timestamp` — get rates nearest to value in Unix time (sec). Depending on InfoServices parameters and stored data, the nearest rates can differ in an hour or more. Client should calculate time difference between request and result timestamps and do its own behavior.
  - `from` — fetch records starting from value in Unix time (sec).
  - `to` — fetch records up to value in Unix time (sec).
  - `limit` — amount of records to retrieve. Maximum is `100`.
  - `coin` — filter response for selected coin only. Specify only one ticker.

- **Response**

  ```ts
  {
    success: boolean,
    date: number, // Unix timestamp of the server time in ms
    last_updated: number, // Unix timestamp of the last tickers update
    version: string, // InfoService version
    result: [
      {
        _id: string,
        tickers: {
          PAIR1: number,
          // ...
          PAIR_N: number
        },
        date: number
      }
    ]
  }
  ```

  Where `results` array includes all of requested historical data. Field `_id` is internal database's document identifier.

- **Examples**

  To get rates for ADM token nearest to `1557525409` timestamp:

  ```
  http://localhost:36668/getHistory?timestamp=1557525409&coin=ADM
  ```

  ```jsonc
  {
    "success": true,
    "date": 1557639105856,
    "last_updated": 1557521811231,
    "version": "4.0.0",
    "result": [
      {
        "_id": "5cd7299fff5980058cebdceb",
        "tickers": {
          "ADM/USD": 0.03011223,
          "ADM/RUB": 1.96115985,
          "ADM/EUR": 0.02688229,
          "ADM/CNY": 0.20478986,
          "ADM/JPY": 3.32195872,
          "ADM/BTC": 0.00000478,
          "ADM/ETH": 0.00017551,
        },
        "date": 1557521811231,
      },
    ],
  }
  ```

  To get 2 rates records between `1557525409` and `1557535409` timestamps:

  ```
  http://localhost:36668/getHistory?from=1557525409&to=1557535409&limit=2
  ```

  ```jsonc
  {
    "success": true,
    "date": 1557641417204,
    "last_updated": 1557521811231,
    "version": "4.0.0",
    "result": [
      {
        "_id": "5cd7299fff5980058cebdcee",
        "tickers": {
          "USD/RUB": 65.12835,
          "RUB/USD": 0.0153543,
          "EUR/RUB": 72.9536,
          "USD/EUR": 0.89273662,
          "GBR/RUB": 84.8135,
          // ...
        },
        "date": 1557532610294,
      },
      {
        "_id": "5cd7299fff5980058cebdced",
        "tickers": {
          "USD/RUB": 65.12835,
          "RUB/USD": 0.0153543,
          "EUR/RUB": 72.9536,
          "USD/EUR": 0.89273662,
          "GBR/RUB": 84.8135,
          // ...
        },
        "date": 1557529010543,
      },
    ],
  }
  ```
