### `/balance-sheet` API

**Request:**
- **Method:** GET
- **URL:** `/balance-sheet`
- **Parameters:** 
  - `date`: 可以指定某一日的資料，例如: '2023-08-07'

**Response:**
```json
{
  "success": true,
  "code": "00000000",
  "reason": "ERROR_MESSAGE.SUCCESS",
  "data": {
    "id": "balance_sheet-1677446400_1677532799",  // 2023-08-21的0點至23點59分59秒的Unix時間戳
    "date": "2023-08-21",
    "assets": {
      "totalAmountFairValue": 1000000,
      "items": {
        "accountsReceivable": [
          {
              "currency": "ETH",
              "amount": 150,
              "fairValue": 200000
          },
        ],
        "cryptocurrency": [
          {
              "currency": "BTC",
              "amount": 10,
              "fairValue": 450000
          },
        ],
        "cashAndCashEquivalent": [
          {
              "currency": "USD",
              "amount": 300000,
              "fairValue": 300000
          },
        ],
        // ... 其他資產資訊
      }
    },
    "liabilities": {
      "totalAmountFairValue": 400000,
      "items": {
        "accountsPayable": [
          {
              "currency": "USD",
              "amount": 150000,
              "fairValue": 150000
          },
        ],
        "userDeposit": [
          {
              "currency": "ETH",
              "amount": 50,
              "fairValue": 150000
          },
        ],
        // ... 其他負債資訊
      },
    },
    "equity": {
      "totalAmountFairValue": 600000,
      "items": {
        "retainedEarnings": [
          {
            "currency": "USDT",
            "amount": 350000,
            "fairValue": 350000
          },
          {
            "currency": "BTC",
            "amount": 5,
            "fairValue": 225000
          }
        ],
        "capital": [
          {
            "currency": "ETH",
            "amount": 150,
            "fairValue": 200000
          }
        ],
        // ... 其他股東權益項目
      }
    }
  }
}

```

### `/cash-flow` API

**Request:**
- **Method:** GET
- **URL:** `/cash-flow`
- **Parameters:** 
  - `date`: 可以指定某一日的資料，例如: '2023-08-07'

**Response:**
```json
{
  "title": "加密貨幣交易所現金流量表 (Cryptocurrency Exchange Cash Flow Statement)",
  "operatingActivities": {
    "customerDeposits": {
      "totalDepositAmountFairValue": 10500000,
      "details": [
        {
          "amount": 5000000,
          "currency": "USD",
          "fairValue": 5000000
        },
        // ... 其他操作活動資訊
      ]
    },
    // ... 其他現金流量表資訊
  }
}
```

### `/comprehensive-income` API

**Request:**
- **Method:** GET
- **URL:** `/comprehensive-income`
- **Parameters:** 
  - `date`: 可以指定某一日的資料，例如: '2023-08-07'

**Response:**
```json
```

### `/exchange-rates` API

**Request:**
- **Method:** GET
- **URL:** `/exchange-rates`
- **Parameters:** 
  - `startDate`: 開始日期，例如: '2023-08-01'
  - `endDate`: 結束日期，例如: '2023-08-31'

**Response:**
```json
{
  "success": true,
  "code": "00000000",
  "reason": "ERROR_MESSAGE.SUCCESS",
  "data": {
    "ETH": [
      {
        "date": "2023-08-01 00:00",
        "timestamp": 1691366400,
        "buyPrice": 1829.4,
        "sellPrice": 1829.4,
        "fairValue": 1829.4
      },
      // ... 其他每小時的 ETH 匯率資訊
    ],
    "BTC": [
      {
        "date": "2023-08-01 01:00",
        "timestamp": 1691370000,
        "buyPrice": 29179.3,
        "sellPrice": 29179.3,
        "fairValue": 29179.3
      },
      // ... 其他每小時的 BTC 匯率資訊
    ],
    "USDT": [
      {
        "date": "2023-08-01 02:00",
        "timestamp": 1691373600,
        "buyPrice": 1,
        "sellPrice": 1,
        "fairValue": 1
      },
      // ... 其他每小時的 USDT 匯率資訊
    ],
    "USDC": [
      {
        "date": "2023-08-01 03:00",
        "timestamp": 1691377200,
        "buyPrice": 1,
        "sellPrice": 1,
        "fairValue": 1
      },
      // ... 其他每小時的 USDC 匯率資訊
    ]
  }
}
```
