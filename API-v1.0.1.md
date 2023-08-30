### `/balance-sheet` API

**Request:**
- **Method:** GET
- **URL:** `/balance-sheet`
- **Parameters:** 
  - `date`: 可以指定某一日的資料，例如: '2023-08-23'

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
            "totalAmountFairValue": 196037.3336277773,
            "totalAmountCostValue": 209798.7336277773,
            "items": {
                "retainedEarnings": {
                    "totalAmountFairValue": 4645.833627777336,
                    "totalAmountCostValue": 4645.833627777336,
                    "items": {
                        "USDT": {
                            "amount": 4645.833627777336,
                            "costValue": 4645.833627777336,
                            "fairValue": 4645.833627777336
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
  "success": true,
  "code": "00000000",
  "reason": "ERROR_MESSAGE.SUCCESS",
  "data": {
    "id": "cash_flow-1234567890",
    "date": "2023-08-25T00:00:00.000Z",
    "operatingActivities": {
      "cashDepositedByCustomers": {
        "totalAmountFairValue": 1000000,
        "items": {
          "USD": {
            "amount": 1000000,
            "fairValue": 1000000
          }
        }
      },
      "cashWithdrawnByCustomers": {
        "totalAmountFairValue": 800000,
        "items": {
          "USD": {
            "amount": 800000,
            "fairValue": 800000
          }
        }
      },
      "purchaseOfCryptocurrencies": {
        "totalAmountFairValue": 500000,
        "items": {
          "BTC": {
            "amount": 10,
            "fairValue": 50000,
            "costValue": 45000
          }
        }
      },
      ...
      "cashReceivedFromCustomersForTransactionFee": {
        "totalAmountFairValue": 50000,
        "items": {
          "USD": {
            "amount": 50000,
            "fairValue": 50000
          }
        }
      },
      ...
    },
    "supplementalScheduleOfNonCashOperatingActivities": {
      "cryptocurrenciesDepositedByCustomers": {
        "totalAmountFairValue": 10,
        "items": {
          "BTC": {
            "amount": 10,
            "fairValue": 50000,
            "costValue": 48000
          }
        }
      },
      "cryptocurrenciesWithdrawnByCustomers": {
        "totalAmountFairValue": 8,
        "items": {
          "BTC": {
            "amount": 8,
            "fairValue": 40000,
            "costValue": 38000
          }
        }
      },
      ...
      "cryptocurrenciesReceivedFromCustomersForTransactionFee": {
        "totalAmountFairValue": 0.5,
        "items": {
          "BTC": {
            "amount": 0.5,
            "fairValue": 2500,
            "costValue": 2400
          }
        }
      },
      ...
    },
    "otherSupplementaryItems": {
      "relatedToCash": {
        "effectOfExchangeRatesOnCash": {
          "totalAmountFairValue": 500,
          "items": {
            "USD": {
              "amount": 500,
              "fairValue": 500
            }
          }
        },
        ...
      },
      "relatedToNonCash": {
        "valuationAdjustmentForCryptocurrencies": {
          "totalAmountFairValue": 5,
          "items": {
            "BTC": {
              "amount": 5,
              "fairValue": 250,
              "costValue": 230
            }
          }
        },
        ...
      }
    }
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
