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
        "id": "balance_sheet-1694563200_1694649599",
        "date": "2023-09-12T16:00:00.000Z",
        "assets": {
            "totalAmountFairValue": 0,
            "weightedAverageCost": 0,
            "details": {
                "accountsReceivable": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {}
                },
                "cryptocurrency": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {}
                },
                "cashAndCashEquivalent": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {}
                }
            }
        },
        "nonAssets": {
            "totalAmountFairValue": 0,
            "weightedAverageCost": 0,
            "details": {
                "accountsReceivable": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {}
                },
                "cashAndCashEquivalent": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {}
                }
            }
        },
        "liabilities": {
            "totalAmountFairValue": -1580.072662926,
            "weightedAverageCost": -1580.072662926,
            "details": {
                "accountsPayable": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {}
                },
                "userDeposit": {
                    "totalAmountFairValue": -1580.072662926,
                    "weightedAverageCost": -1580.072662926,
                    "breakdown": {
                        "USDT": {
                            "name": "USDT",
                            "amount": "12782.68243707400001",
                            "fairValue": "12782.68243707400001"
                        },
                        "ETH": {
                            "name": "ETH",
                            "amount": "-5.62",
                            "fairValue": "-9109.2051"
                        },
                        "BTC": {
                            "name": "BTC",
                            "amount": "-0.2",
                            "fairValue": "-5253.55"
                        }
                    }
                }
            }
        },
        "equity": {
            "totalAmountFairValue": 239.0413,
            "weightedAverageCost": 239.0413,
            "details": {
                "retainedEarnings": {
                    "totalAmountFairValue": 239.0413,
                    "weightedAverageCost": 239.0413,
                    "breakdown": {
                        "USDT": {
                            "name": "USDT",
                            "amount": "239.0413",
                            "fairValue": "239.0413"
                        },
                        "ETH": {
                            "name": "ETH",
                            "amount": "0",
                            "fairValue": "0"
                        },
                        "BTC": {
                            "name": "BTC",
                            "amount": "0",
                            "fairValue": "0"
                        }
                    }
                },
                "capital": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {}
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
      "disposalOfCryptocurrencies": {
        "totalAmountFairValue": 450000,
        "items": {
          "BTC": {
            "amount": 9,
            "fairValue": 50000,
            "costValue": 45000
          }
        }
      },
      "cashPaidToSuppliersForExpenses": {
        "totalAmountFairValue": 100000,
        "items": {
          "USD": {
            "amount": 100000,
            "fairValue": 100000
          }
        }
      },
      "cashReceivedFromCustomersAsTransactionFee": {
        "totalAmountFairValue": 5000,
        "items": {
          "USD": {
            "amount": 5000,
            "fairValue": 5000
          }
        }
      },
      "cashReceivedFromCustomersForLiquidationInCFDTrading": {
        "totalAmountFairValue": 200000,
        "items": {
          "USD": {
            "amount": 200000,
            "fairValue": 200000
          }
        }
      },
      "cashPaidToCustomersAsRebatesForTransactionFees": {
        "totalAmountFairValue": 1000,
        "items": {
          "USD": {
            "amount": 1000,
            "fairValue": 1000
          }
        }
      },
      "cashPaidToCustomersForCFDTradingProfits": {
        "totalAmountFairValue": 150000,
        "items": {
          "USD": {
            "amount": 150000,
            "fairValue": 150000
          }
        }
      },
      "insuranceFundForPerpetualContracts": {
        "totalAmountFairValue": 50000,
        "items": {
          "USD": {
            "amount": 50000,
            "fairValue": 50000
          }
        }
      },
      "cashPaidToCustomersForFundingRatesInPerpetualContract": {
        "totalAmountFairValue": 10000,
        "items": {
          "USD": {
            "amount": 10000,
            "fairValue": 10000
          }
        }
      },
      "cashPaidToCustomersForPerpetualContractProfits": {
        "totalAmountFairValue": 120000,
        "items": {
          "USD": {
            "amount": 120000,
            "fairValue": 120000
          }
        }
      },
      "cashReceivedFromCustomersForLiquidationInPerpetualContract": {
        "totalAmountFairValue": 130000,
        "items": {
          "USD": {
            "amount": 130000,
            "fairValue": 130000
          }
        }
      }
    },
    "investingActivities": {
      "details": "略"
    },
    "financingActivities": {
      "proceedsFromIssuanceOfCommonStock": {
        "totalAmountFairValue": 500000,
        "items": {
          "USD": {
            "amount": 500000,
            "fairValue": 500000
          }
        }
      },
      "longTermDebt": {
        "totalAmountFairValue": 300000,
        "items": {
          "USD": {
            "amount": 300000,
            "fairValue": 300000
          }
        }
      },
      "shortTermBorrowings": {
        "totalAmountFairValue": 100000,
        "items": {
          "USD": {
            "amount": 100000,
            "fairValue": 100000
          }
        }
      },
      "paymentsOfDividends": {
        "totalAmountFairValue": 50000,
        "items": {
          "USD": {
            "amount": 50000,
            "fairValue": 50000
          }
        }
      },
      "treasuryStock": {
        "totalAmountFairValue": 200000,
        "items": {
          "USD": {
            "amount": 200000,
            "fairValue": 200000
          }
        }
      }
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
      "cryptocurrencyInflows": {
        "totalAmountFairValue": 5,
        "items": {
          "BTC": {
            "amount": 5,
            "fairValue": 25000,
            "costValue": 24000
          }
        }
      },
      "cryptocurrencyOutflows": {
        "totalAmountFairValue": 3,
        "items": {
          "BTC": {
            "amount": 3,
            "fairValue": 15000,
            "costValue": 14500
          }
        }
      },
      "purchaseOfCryptocurrenciesWithNonCashConsideration": {
        "totalAmountFairValue": 2,
        "items": {
          "BTC": {
            "amount": 2,
            "fairValue": 10000,
            "costValue": 9800
          }
        }
      },
      "disposalOfCryptocurrenciesForNonCashConsideration": {
        "totalAmountFairValue": 1,
        "items": {
          "BTC": {
            "amount": 1,
            "fairValue": 5000,
            "costValue": 4900
          }
        }
      },
      "cryptocurrenciesReceivedFromCustomersAsTransactionFees": {
        "totalAmountFairValue": 0.5,
        "items": {
          "BTC": {
            "amount": 0.5,
            "fairValue": 2500,
            "costValue": 2400
          }
        }
      },
      "cryptocurrenciesReceivedFromCustomersForLiquidationInCFDTrading": {
        "totalAmountFairValue": 0.3,
        "items": {
          "BTC": {
            "amount": 0.3,
            "fairValue": 1500,
            "costValue": 1450
          }
        }
      },
      "cryptocurrenciesPaidToCustomersAsRebatesForTransactionFees": {
        "totalAmountFairValue": 0.1,
        "items": {
          "BTC": {
            "amount": 0.1,
            "fairValue": 500,
            "costValue": 480
          }
        }
      },
      "cryptocurrenciesPaidToSuppliersForExpenses": {
        "totalAmountFairValue": 0.2,
        "items": {
          "BTC": {
            "amount": 0.2,
            "fairValue": 1000,
            "costValue": 960
          }
        }
      },
      "cryptocurrenciesPaidToCustomersForCFDTradingProfits": {
        "totalAmountFairValue": 0.4,
        "items": {
          "BTC": {
            "amount": 0.4,
            "fairValue": 2000,
            "costValue": 1920
          }
        }
      },
      "insuranceFundForPerpetualContractsWithNonCashConsideration": {
        "totalAmountFairValue": 0.6,
        "items": {
          "BTC": {
            "amount": 0.6,
            "fairValue": 3000,
            "costValue": 2880
          }
        }
      },
      "cryptocurrenciesReceivedFromCustomersForLiquidationInPerpetualContract": {
        "totalAmountFairValue": 0.7,
        "items": {
          "BTC": {
            "amount": 0.7,
            "fairValue": 3500,
            "costValue": 3360
          }
        }
      },
      "cryptocurrenciesPaidToCustomersForPerpetualContractProfits": {
        "totalAmountFairValue": 0.8,
        "items": {
          "BTC": {
            "amount": 0.8,
            "fairValue": 4000,
            "costValue": 3840
          }
        }
      },
      "cryptocurrenciesPaidToCustomersForFundingRatesInPerpetualContract": {
        "totalAmountFairValue": 0.9,
        "items": {
          "BTC": {
            "amount": 0.9,
            "fairValue": 4500,
            "costValue": 4320
          }
        }
      },
      "cryptocurrenciesPaidToCustomersForProfitsInPerpetualContract": {
        "totalAmountFairValue": 1.0,
        "items": {
          "BTC": {
            "amount": 1.0,
            "fairValue": 5000,
            "costValue": 4800
          }
        }
      }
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
        "cashCashEquivalentsAndRestrictedCashBeginningOfPeriod": {
          "totalAmountFairValue": 1000000,
          "items": {
            "USD": {
              "amount": 1000000,
              "fairValue": 1000000
            }
          }
        },
        "cashCashEquivalentsAndRestrictedCashEndOfPeriod": {
          "totalAmountFairValue": 1100000,
          "items": {
            "USD": {
              "amount": 1100000,
              "fairValue": 1100000
            }
          }
        },
        "netIncreaseDecreaseInCashCashEquivalentsAndRestrictedCash": {
          "totalAmountFairValue": 100000,
          "items": {
            "USD": {
              "amount": 100000,
              "fairValue": 100000
            }
          }
        }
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
        "cryptocurrenciesBeginningOfPeriod": {
          "totalAmountFairValue": 50,
          "items": {
            "BTC": {
              "amount": 50,
              "fairValue": 2500,
              "costValue": 2400
            }
          }
        },
        "cryptocurrenciesEndOfPeriod": {
          "totalAmountFairValue": 55,
          "items": {
            "BTC": {
              "amount": 55,
              "fairValue": 2750,
              "costValue": 2640
            }
          }
        },
        "netIncreaseDecreaseInCryptocurrencies": {
          "totalAmountFairValue": 5,
          "items": {
            "BTC": {
              "amount": 5,
              "fairValue": 250,
              "costValue": 240
            }
          }
        }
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
{
    "success": true,
    "code": "00000000",
    "reason": "ERROR_MESSAGE.SUCCESS",
    "data": {
        "id": "comprehensive_icome-1693785600_1693871999",
        "startDate": "2023-08-04T16:00:00.000Z",
        "endDate": "2023-09-03T16:00:00.000Z",
        "income": {
            "weightedAverageCost": 5170.671840689536,
            "details": {
                "transactionFee": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USDT": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "USDT",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "spreadFee": {
                    "totalAmountFairValue": 5084.259880689536,
                    "weightedAverageCost": 5084.259880689536,
                    "breakdown": {
                        "USDT": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "USDT",
                            "amount": 5084.259880689536,
                            "weightedAverageCost": 5084.259880689536,
                            "fairValue": 5084.259880689536
                        }
                    }
                },
                "guaranteedStopFee": {
                    "totalAmountFairValue": 86.41196,
                    "weightedAverageCost": 86.41196000000001,
                    "breakdown": {
                        "USDT": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "USDT",
                            "amount": 86.41196000000001,
                            "weightedAverageCost": 86.41196000000001,
                            "fairValue": 86.41196
                        }
                    }
                },
                "liquidationFee": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USDT": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "USDT",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "withdrawalFee": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USDT": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "USDT",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "depositFee": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USDT": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "USDT",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
            }
        },
        "costs": {
            "weightedAverageCost": 0,
            "details": {
                "technicalProviderFee": 0,
                "marketDataProviderFee": 0,
                "newCoinListingCost": 0
            }
        },
        "operatingExpenses": {
            "weightedAverageCost": 0,
            "details": {
                "salaries": 0,
                "rent": 0,
                "marketing": 0,
                "commissionRebates": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "ETH": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "ETH",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "BTC": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "BTC",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "USDT": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "USDT",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                }
            }
        },
        "financialCosts": {
            "weightedAverageCost": 0,
            "details": {
                "interestExpense": 0,
                "cryptocurrencyForexLosses": 0,
                "fiatToCryptocurrencyConversionLosses": 0,
                "cryptocurrencyToFiatConversionLosses": 0,
                "fiatToFiatConversionLosses": 0
            }
        },
        "otherGainsLosses": {
            "weightedAverageCost": 0,
            "details": {
                "investmentGains": 0,
                "forexGains": 0,
                "cryptocurrencyGains": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "ETH": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "ETH",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "BTC": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "BTC",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "USDT": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "USDT",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                }
            }
        },
        "netProfit": 5170.671840689536
    }
}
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
