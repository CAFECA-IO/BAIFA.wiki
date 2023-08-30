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
  "id": "123456789",
  "date": "2023-08-25T00:00:00.000Z",
  "operatingActivities": {
    "fiatDepositedByCustomers": {
      "totalAmountFairValue": 5000000,
      "totalAmountCostValue": 5000000,
      "items": {
        "USD": {
          "amount": 5000000,
          "fairValue": 5000000,
          "costValue": 5000000
        }
      }
    },
    "cryptoDepositedByCustomers": {
      "totalAmountFairValue": 5500000,
      "totalAmountCostValue": 5500000,
      "items": {
        "BTC": {
          "amount": 10,
          "fairValue": 450000,
          "costValue": 450000
        },
        "ETH": {
          "amount": 500,
          "fairValue": 1500000,
          "costValue": 1500000
        },
        "USDT": {
          "amount": 1000000,
          "fairValue": 1000000,
          "costValue": 1000000
        }
      }
    },
    "fiatWithdrawnByCustomers": {
      "totalAmountFairValue": 4000000,
      "totalAmountCostValue": 4000000,
      "items": {
        "USD": {
          "amount": 4000000,
          "fairValue": 4000000,
          "costValue": 4000000
        }
      }
    },
    "cryptoWithdrawnByCustomers": {
      "totalAmountFairValue": 4000000,
      "totalAmountCostValue": 4000000,
      "items": {
        "BTC": {
          "amount": 8,
          "fairValue": 360000,
          "costValue": 360000
        },
        "ETH": {
          "amount": 400,
          "fairValue": 1200000,
          "costValue": 1200000
        },
        "USDT": {
          "amount": 800000,
          "fairValue": 800000,
          "costValue": 800000
        }
      }
    },
    "transactionFeeIncome": {
      "totalAmountFairValue": 1500000,
      "totalAmountCostValue": 1500000,
      "items": {
        "ETH": {
          "amount": 500,
          "fairValue": 1500000,
          "costValue": 1500000
        }
      }
    },
    "tradingIncome": {
      "totalAmountFairValue": 300000,
      "totalAmountCostValue": 300000,
      "items": {
        "USD": {
          "amount": 300000,
          "fairValue": 300000,
          "costValue": 300000
        }
      }
    },
    "tradingExpenses": {
      "totalAmountFairValue": 300000,
      "totalAmountCostValue": 300000,
      "items": {
        "ETH": {
          "amount": 100,
          "fairValue": 300000,
          "costValue": 300000
        }
      }
    },
    "interestExpense": {
      "totalAmountFairValue": 450000,
      "totalAmountCostValue": 450000,
      "items": {
        "BTC": {
          "amount": 50,
          "fairValue": 450000,
          "costValue": 450000
        }
      }
    }
  },
  "investingActivities": {},
  "financingActivities": {
    "capitalIncrease": {
      "totalAmountFairValue": 5000000,
      "totalAmountCostValue": 5000000,
      "items": {
        "USD": {
          "amount": 5000000,
          "fairValue": 5000000,
          "costValue": 5000000
        }
      }
    },
    "debtRepayment": {
      "totalAmountFairValue": 135000,
      "totalAmountCostValue": 135000,
      "items": {
        "BTC": {
          "amount": 3,
          "fairValue": 135000,
          "costValue": 135000
        }
      }
    },
    "dividendPayments": {
      "totalAmountFairValue": 1500000,
      "totalAmountCostValue": 1500000,
      "items": {
        "ETH": {
          "amount": 500,
          "fairValue": 1500000,
          "costValue": 1500000
        }
      }
    },
    "proceedsFromIssuanceOfCommonStock": {
      "totalAmountFairValue": 0,
      "totalAmountCostValue": 0,
      "items": {}
    },
    "treasuryStock": {
      "totalAmountFairValue": 0,
      "totalAmountCostValue": 0,
      "items": {}
    }
  },
  "nonCashOperatingActivities": {}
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
