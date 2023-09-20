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
        "id": "cash_flow-1695081600_1695167999",
        "startDate": "2023-08-19T16:00:00.000Z",
        "endDate": "2023-09-18T16:00:00.000Z",
        "operatingActivities": {
            "weightedAverageCost": 0,
            "details": {
                "cashDepositedByCustomers": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "TWD": {
                            "currencyType": "FIAT",
                            "name": "TWD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "HKD": {
                            "currencyType": "FIAT",
                            "name": "HKD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "cashWithdrawnByCustomers": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "TWD": {
                            "currencyType": "FIAT",
                            "name": "TWD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "HKD": {
                            "currencyType": "FIAT",
                            "name": "HKD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "purchaseOfCryptocurrencies": {
                    "dateRange": {
                        "start": "2023-08-19T16:00:00.000Z",
                        "end": "2023-09-18T16:00:00.000Z"
                    },
                    "type": "FIAT_TO_CRYPTO",
                    "weightedAverageCost": 0,
                    "totalAmountFairValue": 0,
                    "details": [
                        {
                            "from": {
                                "currencyType": "FIAT",
                                "name": "USD",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            },
                            "to": {
                                "currencyType": "CRYPTOCURRENCY",
                                "name": "BTC",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            }
                        }
                    ]
                },
                "disposalOfCryptocurrencies": {
                    "dateRange": {
                        "start": "2023-08-19T16:00:00.000Z",
                        "end": "2023-09-18T16:00:00.000Z"
                    },
                    "type": "CRYPTO_TO_FIAT",
                    "weightedAverageCost": 0,
                    "totalAmountFairValue": 0,
                    "details": []
                },
                "cashPaidToSuppliersForExpenses": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "TWD": {
                            "currencyType": "FIAT",
                            "name": "TWD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "HKD": {
                            "currencyType": "FIAT",
                            "name": "HKD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "cashReceivedFromCustomersAsTransactionFee": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "TWD": {
                            "currencyType": "FIAT",
                            "name": "TWD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "HKD": {
                            "currencyType": "FIAT",
                            "name": "HKD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "cashReceivedFromCustomersForLiquidationInCFDTrading": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "TWD": {
                            "currencyType": "FIAT",
                            "name": "TWD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "HKD": {
                            "currencyType": "FIAT",
                            "name": "HKD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "cashPaidToCustomersAsRebatesForTransactionFees": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "TWD": {
                            "currencyType": "FIAT",
                            "name": "TWD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "HKD": {
                            "currencyType": "FIAT",
                            "name": "HKD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "cashPaidToCustomersForCFDTradingProfits": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "TWD": {
                            "currencyType": "FIAT",
                            "name": "TWD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "HKD": {
                            "currencyType": "FIAT",
                            "name": "HKD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "insuranceFundForPerpetualContracts": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "TWD": {
                            "currencyType": "FIAT",
                            "name": "TWD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "HKD": {
                            "currencyType": "FIAT",
                            "name": "HKD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "cashPaidToCustomersForFundingRatesInPerpetualContract": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "TWD": {
                            "currencyType": "FIAT",
                            "name": "TWD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "HKD": {
                            "currencyType": "FIAT",
                            "name": "HKD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "cashPaidToCustomersForPerpetualContractProfits": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "TWD": {
                            "currencyType": "FIAT",
                            "name": "TWD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "HKD": {
                            "currencyType": "FIAT",
                            "name": "HKD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "cashReceivedFromCustomersForLiquidationInPerpetualContract": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "TWD": {
                            "currencyType": "FIAT",
                            "name": "TWD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "HKD": {
                            "currencyType": "FIAT",
                            "name": "HKD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                }
            }
        },
        "investingActivities": {
            "weightedAverageCost": 0,
            "details": {}
        },
        "financingActivities": {
            "weightedAverageCost": 0,
            "details": {
                "proceedsFromIssuanceOfCommonStock": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "TWD": {
                            "currencyType": "FIAT",
                            "name": "TWD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "HKD": {
                            "currencyType": "FIAT",
                            "name": "HKD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "longTermDebt": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "TWD": {
                            "currencyType": "FIAT",
                            "name": "TWD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "HKD": {
                            "currencyType": "FIAT",
                            "name": "HKD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "shortTermBorrowings": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "TWD": {
                            "currencyType": "FIAT",
                            "name": "TWD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "HKD": {
                            "currencyType": "FIAT",
                            "name": "HKD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "paymentsOfDividends": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "TWD": {
                            "currencyType": "FIAT",
                            "name": "TWD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "HKD": {
                            "currencyType": "FIAT",
                            "name": "HKD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "treasuryStock": {
                    "totalAmountFairValue": 0,
                    "weightedAverageCost": 0,
                    "breakdown": {
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "TWD": {
                            "currencyType": "FIAT",
                            "name": "TWD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "HKD": {
                            "currencyType": "FIAT",
                            "name": "HKD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                }
            }
        },
        "supplementalScheduleOfNonCashOperatingActivities": {
            "weightedAverageCost": 1116.7617578,
            "details": {
                "cryptocurrenciesDepositedByCustomers": {
                    "totalAmountFairValue": 900,
                    "weightedAverageCost": 900,
                    "breakdown": {
                        "ETH": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "ETH",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "USDT": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "USDT",
                            "amount": 900,
                            "weightedAverageCost": 900,
                            "fairValue": 900
                        },
                        "BTC": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "BTC",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "cryptocurrenciesWithdrawnByCustomers": {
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
                        "USDT": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "USDT",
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
                        }
                    }
                },
                "cryptocurrencyInflows": {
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
                },
                "cryptocurrencyOutflows": {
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
                },
                "purchaseOfCryptocurrenciesWithNonCashConsideration": {
                    "dateRange": {
                        "start": "2023-08-19T16:00:00.000Z",
                        "end": "2023-09-18T16:00:00.000Z"
                    },
                    "type": "STABLECOIN_TO_CRYPTO",
                    "weightedAverageCost": 0,
                    "totalAmountFairValue": 0,
                    "details": []
                },
                "disposalOfCryptocurrenciesForNonCashConsideration": {
                    "dateRange": {
                        "start": "2023-08-19T16:00:00.000Z",
                        "end": "2023-09-18T16:00:00.000Z"
                    },
                    "type": "CRYPTO_TO_STABLECOIN",
                    "weightedAverageCost": 0,
                    "totalAmountFairValue": 0,
                    "details": []
                },
                "cryptocurrenciesReceivedFromCustomersAsTransactionFees": {
                    "totalAmountFairValue": 581.4717578,
                    "weightedAverageCost": 581.4717578,
                    "breakdown": {
                        "ETH": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "ETH",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "USDT": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "USDT",
                            "amount": 581.4717578,
                            "weightedAverageCost": 581.4717578,
                            "fairValue": 581.4717578
                        },
                        "BTC": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "BTC",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "cryptocurrenciesReceivedFromCustomersForLiquidationInCFDTrading": {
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
                },
                "cryptocurrenciesPaidToCustomersAsRebatesForTransactionFees": {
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
                },
                "cryptocurrenciesPaidToSuppliersForExpenses": {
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
                },
                "cryptocurrenciesPaidToCustomersForCFDTradingProfits": {
                    "totalAmountFairValue": -364.71,
                    "weightedAverageCost": -364.71,
                    "breakdown": {
                        "ETH": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "ETH",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        },
                        "USDT": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "USDT",
                            "amount": -364.71,
                            "weightedAverageCost": -364.71,
                            "fairValue": -364.71
                        },
                        "BTC": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "BTC",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "insuranceFundForPerpetualContractsWithNonCashConsideration": {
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
                },
                "cryptocurrenciesReceivedFromCustomersForLiquidationInPerpetualContract": {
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
                },
                "cryptocurrenciesPaidToCustomersForPerpetualContractProfits": {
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
                },
                "cryptocurrenciesPaidToCustomersForFundingRatesInPerpetualContract": {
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
                },
                "cryptocurrenciesPaidToCustomersForProfitsInPerpetualContract": {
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
        "otherSupplementaryItems": {
            "weightedAverageCost": 0,
            "details": {
                "relatedToCash": {
                    "effectOfExchangeRatesOnCash": {
                        "totalAmountFairValue": 0,
                        "weightedAverageCost": 0,
                        "breakdown": {
                            "USD": {
                                "currencyType": "FIAT",
                                "name": "USD",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            },
                            "TWD": {
                                "currencyType": "FIAT",
                                "name": "TWD",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            },
                            "HKD": {
                                "currencyType": "FIAT",
                                "name": "HKD",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            }
                        }
                    },
                    "cashCashEquivalentsAndRestrictedCashBeginningOfPeriod": {
                        "totalAmountFairValue": 0,
                        "weightedAverageCost": 0,
                        "breakdown": {
                            "USD": {
                                "currencyType": "FIAT",
                                "name": "USD",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            },
                            "TWD": {
                                "currencyType": "FIAT",
                                "name": "TWD",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            },
                            "HKD": {
                                "currencyType": "FIAT",
                                "name": "HKD",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            }
                        }
                    },
                    "cashCashEquivalentsAndRestrictedCashEndOfPeriod": {
                        "totalAmountFairValue": 0,
                        "weightedAverageCost": 0,
                        "breakdown": {
                            "USD": {
                                "currencyType": "FIAT",
                                "name": "USD",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            },
                            "TWD": {
                                "currencyType": "FIAT",
                                "name": "TWD",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            },
                            "HKD": {
                                "currencyType": "FIAT",
                                "name": "HKD",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            }
                        }
                    },
                    "netIncreaseDecreaseInCashCashEquivalentsAndRestrictedCash": {
                        "totalAmountFairValue": 0,
                        "weightedAverageCost": 0,
                        "breakdown": {
                            "USD": {
                                "currencyType": "FIAT",
                                "name": "USD",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            },
                            "TWD": {
                                "currencyType": "FIAT",
                                "name": "TWD",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            },
                            "HKD": {
                                "currencyType": "FIAT",
                                "name": "HKD",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            }
                        }
                    }
                },
                "relatedToNonCash": {
                    "valuationAdjustmentForCryptocurrencies": {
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
                    },
                    "cryptocurrenciesBeginningOfPeriod": {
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
                    },
                    "cryptocurrenciesEndOfPeriod": {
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
                    },
                    "netIncreaseDecreaseInCryptocurrencies": {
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
