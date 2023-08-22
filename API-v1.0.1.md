### 1. `/balance-sheet` API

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
    "date": "2023-08-21",
    "assets": {
      "totalAmountInUSD": 1000000,
      "items": [
        {
          "type": "accountsReceivable",
          "currency": "USD",
          "amount": 200000,
          "fairValue": 200000
        },
        {
          "type": "cryptocurrency",
          "currency": "BTC",
          "amount": 10,
          "fairValue": 450000
        },
        {
          "type": "cashAndCashEquivalent",
          "currency": "USD",
          "amount": 300000,
          "fairValue": 300000
        },
        // ... 其他資產資訊
      ]
    },
    "liabilities": {
      "totalAmountInUSD": 400000,
      "items": [
        {
          "type": "accountsPayable",
          "currency": "USD",
          "amount": 150000,
          "fairValue": 150000
        },
        {
          "type": "userHold",
          "currency": "ETH",
          "amount": 50,
          "fairValue": 150000
        },
        // ... 其他負債資訊
      ]
    },
    "equity": {
      "totalAmountInUSD": 600000,
      "items": {
        "retainedEarnings": [
          {
            "currency": "USD",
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
            "currency": "USD",
            "amount": 200000,
            "fairValue": 200000
          }
        ],
        // ... 其他股東權益項目
      }
    }
  }
}

```

### 2. `/cash-flow` API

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
      "totalDepositAmountInUSD": 10500000,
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

### 3. `/exchange-rates` API

**Request:**
- **Method:** GET
- **URL:** `/exchange-rates`
- **Parameters:** 
  - `date`: 可以指定某一日的資料，例如: '2023-08-07'

**Response:**
```json
{
  "exchangeRates": {
    "ETH": {
      "currency": "ETH",
      "buyPrice": 1829.4,
      "sellPrice": 1829.4,
      "inUSD": 1829.4,
      "timestamp": 1691463709
    },
    "BTC": {
      "currency": "BTC",
      "buyPrice": 29179.3,
      "sellPrice": 29179.3,
      "inUSD": 29179.3,
      "timestamp": 1691463709
    },
    "USDT": {
      "currency": "USDT",
      "buyPrice": 1,
      "sellPrice": 1,
      "inUSD": 1,
      "timestamp": 1691463709
    },
    // ... 其他匯率資訊
  }
}
```

