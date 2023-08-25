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
        "id": "balance_sheet-1692835200_1692921599",
        "date": "2023-08-23T16:00:00.000Z",
        "assets": {
            "totalAmountFairValue": 0,
            "totalAmountCostValue": 0,
            "items": {
                "accountsReceivable": {
                    "totalAmountFairValue": 0,
                    "totalAmountCostValue": 0,
                    "items": {
                        "ETH": {
                            "amount": 0,
                            "costValue": 0,
                            "fairValue": 0,
                        },
                    },
                },
                "cryptocurrency": {
                    "totalAmountFairValue": 0,
                    "totalAmountCostValue": 0,
                    "items": {
                        "USDT": {
                            "amount": 0,
                            "costValue": 0,
                            "fairValue": 0,
                        },
                        "ETH": {
                            "amount": 0,
                            "costValue": 0,
                            "fairValue": 0,
                        },
                    },
                },
                "cashAndCashEquivalent": {
                    "totalAmountFairValue": 0,
                    "totalAmountCostValue": 0,
                    "items": {}
                }
            }
        },
        "liabilities": {
            "totalAmountFairValue": 22403.335594212665,
            "totalAmountCostValue": 22403.335594212665,
            "items": {
                "accountsPayable": {
                    "totalAmountFairValue": 0,
                    "totalAmountCostValue": 0,
                    "items": {}
                },
                "userDeposit": {
                    "totalAmountFairValue": 22403.335594212665,
                    "totalAmountCostValue": 22403.335594212665,
                    "items": {
                        "USDT": {
                            "amount": 22403.335594212665,
                            "costValue": 22403.335594212665,
                            "fairValue": 22403.335594212665
                        }
                    }
                }
            }
        },
        "equity": {
            "totalAmountFairValue": 213794.8355942127,
            "totalAmountCostValue": 227556.2355942127,
            "items": {
                "retainedEarnings": {
                    "totalAmountFairValue": 22403.335594212665,
                    "totalAmountCostValue": 22403.335594212665,
                    "items": {
                        "USDT": {
                            "amount": 22403.335594212665,
                            "costValue": 22403.335594212665,
                            "fairValue": 22403.335594212665
                        }
                    }
                },
                "capital": {
                    "totalAmountFairValue": 191391.5,
                    "totalAmountCostValue": 205152.9,
                    "items": {
                        "BTC": {
                            "amount": 1,
                            "costValue": 26432.9,
                            "fairValue": 26051.5,
                        },
                        "ETH": {
                            "amount": 100,
                            "costValue": 178720,
                            "fairValue": 165340,
                        },
                    },
                }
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
