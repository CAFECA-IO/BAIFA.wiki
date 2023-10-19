### `/balance-sheet` API

**Request:**
- **Method:** GET
- **URL:** `/api/v1/balance-sheet`
- **Parameters:** 
  - `date`: 可以指定某一日的資料，例如: '2023-08-23'

**Response:**
```json
{
    "success": true,
    "code": "00000000",
    "reason": "ERROR_MESSAGE.SUCCESS",
    "data": {
        "id": "balance_sheet-1696464000_1696550399",
        "date": "2023-10-04T16:00:00.000Z",
        "totalAssetsFairValue": 14079.255545262,
        "totalLiabilitiesAndEquityFairValue": 16918.961042336,
        "assets": {
            "totalAmountFairValue": 14079.255545262,
            "weightedAverageCost": 14069.646745262,
            "details": {
                "accountsReceivable": {
                    "totalAmountFairValue": 14079.255545262,
                    "weightedAverageCost": 14069.646745262,
                    "breakdown": {
                        "ETH": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "ETH",
                            "amount": 0,
                            "weightedAverageCost": "580.2534",
                            "fairValue": "583.4666"
                        },
                        "BTC": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "BTC",
                            "amount": 0,
                            "weightedAverageCost": "2192.796",
                            "fairValue": "2179.974"
                        },
                        "USDT": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "USDT",
                            "amount": 0,
                            "weightedAverageCost": "11306.20614526199999",
                            "fairValue": "11306.20614526199999"
                        },
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "cryptocurrency": {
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
                "cashAndCashEquivalent": {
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
            "totalAmountFairValue": 16802.411971936,
            "weightedAverageCost": 16762.929371936,
            "details": {
                "accountsPayable": {
                    "totalAmountFairValue": 15023.136642336,
                    "weightedAverageCost": 14983.654042336,
                    "breakdown": {
                        "ETH": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "ETH",
                            "amount": 0,
                            "weightedAverageCost": "1579.5787",
                            "fairValue": "1590.2021"
                        },
                        "BTC": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "BTC",
                            "amount": 0,
                            "weightedAverageCost": "7400.6865",
                            "fairValue": "7350.5805"
                        },
                        "USDT": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "USDT",
                            "amount": 0,
                            "weightedAverageCost": "6042.871442336",
                            "fairValue": "6042.871442336"
                        },
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "userDeposit": {
                    "totalAmountFairValue": 1779.2753296,
                    "weightedAverageCost": 1779.2753296,
                    "breakdown": {
                        "ETH": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "ETH",
                            "amount": 0,
                            "weightedAverageCost": "0",
                            "fairValue": "0"
                        },
                        "BTC": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "BTC",
                            "amount": 0,
                            "weightedAverageCost": "0",
                            "fairValue": "0"
                        },
                        "USDT": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "USDT",
                            "amount": 0,
                            "weightedAverageCost": "1779.2753296",
                            "fairValue": "1779.2753296"
                        },
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                }
            }
        },
        "equity": {
            "totalAmountFairValue": 116.5490704,
            "weightedAverageCost": 116.5490704,
            "details": {
                "retainedEarnings": {
                    "totalAmountFairValue": 116.5490704,
                    "weightedAverageCost": 116.5490704,
                    "breakdown": {
                        "ETH": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "ETH",
                            "amount": 0,
                            "weightedAverageCost": "0",
                            "fairValue": "0"
                        },
                        "BTC": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "BTC",
                            "amount": 0,
                            "weightedAverageCost": "0",
                            "fairValue": "0"
                        },
                        "USDT": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "USDT",
                            "amount": 0,
                            "weightedAverageCost": "116.5490704",
                            "fairValue": "116.5490704"
                        },
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "capital": {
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
```

### `/cash-flow` API

**Request:**
- **Method:** GET
- **URL:** `/api/v1/cash-flow`
- **Parameters:** 
  - `date`: 可以指定某一日的資料，例如: '2023-08-07'

**Response:**
```json
{
    "success": true,
    "code": "00000000",
    "reason": "ERROR_MESSAGE.SUCCESS",
    "data": {
        "id": "cash_flow-1696464000_1696550399",
        "startDate": "2023-09-04T16:00:00.000Z",
        "endDate": "2023-10-04T16:00:00.000Z",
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
                        }
                    }
                },
                "purchaseOfCryptocurrencies": {
                    "dateRange": {
                        "start": "2023-09-04T16:00:00.000Z",
                        "end": "2023-10-04T16:00:00.000Z"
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
                                "name": "ETH",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            }
                        },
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
                        },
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
                                "name": "USDT",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            }
                        }
                    ]
                },
                "disposalOfCryptocurrencies": {
                    "dateRange": {
                        "start": "2023-09-04T16:00:00.000Z",
                        "end": "2023-10-04T16:00:00.000Z"
                    },
                    "type": "CRYPTO_TO_FIAT",
                    "weightedAverageCost": 0,
                    "totalAmountFairValue": 0,
                    "details": [
                        {
                            "from": {
                                "currencyType": "CRYPTOCURRENCY",
                                "name": "ETH",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            },
                            "to": {
                                "currencyType": "FIAT",
                                "name": "USD",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            }
                        },
                        {
                            "from": {
                                "currencyType": "CRYPTOCURRENCY",
                                "name": "BTC",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            },
                            "to": {
                                "currencyType": "FIAT",
                                "name": "USD",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            }
                        },
                        {
                            "from": {
                                "currencyType": "CRYPTOCURRENCY",
                                "name": "USDT",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            },
                            "to": {
                                "currencyType": "FIAT",
                                "name": "USD",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            }
                        }
                    ]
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
                        }
                    }
                }
            }
        },
        "supplementalScheduleOfNonCashOperatingActivities": {
            "weightedAverageCost": 1223.5902704,
            "details": {
                "cryptocurrenciesDepositedByCustomers": {
                    "totalAmountFairValue": 1100,
                    "weightedAverageCost": 1100,
                    "breakdown": {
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
                            "amount": 1100,
                            "weightedAverageCost": 1100,
                            "fairValue": 1100
                        },
                        "ETH": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "ETH",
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
                        },
                        "ETH": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "ETH",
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
                        "start": "2023-09-04T16:00:00.000Z",
                        "end": "2023-10-04T16:00:00.000Z"
                    },
                    "type": "STABLECOIN_TO_CRYPTO",
                    "weightedAverageCost": 0,
                    "totalAmountFairValue": 0,
                    "details": [
                        {
                            "from": {
                                "currencyType": "CRYPTOCURRENCY",
                                "name": "USDT",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            },
                            "to": {
                                "currencyType": "CRYPTOCURRENCY",
                                "name": "ETH",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            }
                        },
                        {
                            "from": {
                                "currencyType": "CRYPTOCURRENCY",
                                "name": "USDT",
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
                "disposalOfCryptocurrenciesForNonCashConsideration": {
                    "dateRange": {
                        "start": "2023-09-04T16:00:00.000Z",
                        "end": "2023-10-04T16:00:00.000Z"
                    },
                    "type": "CRYPTO_TO_STABLECOIN",
                    "weightedAverageCost": 0,
                    "totalAmountFairValue": 0,
                    "details": [
                        {
                            "from": {
                                "currencyType": "CRYPTOCURRENCY",
                                "name": "ETH",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            },
                            "to": {
                                "currencyType": "CRYPTOCURRENCY",
                                "name": "USDT",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            }
                        },
                        {
                            "from": {
                                "currencyType": "CRYPTOCURRENCY",
                                "name": "BTC",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            },
                            "to": {
                                "currencyType": "CRYPTOCURRENCY",
                                "name": "USDT",
                                "amount": 0,
                                "weightedAverageCost": 0,
                                "fairValue": 0
                            }
                        }
                    ]
                },
                "cryptocurrenciesReceivedFromCustomersAsTransactionFees": {
                    "totalAmountFairValue": 97.7902704,
                    "weightedAverageCost": 97.7902704,
                    "breakdown": {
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
                            "amount": 97.7902704,
                            "weightedAverageCost": 97.7902704,
                            "fairValue": 97.7902704
                        },
                        "ETH": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "ETH",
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
                    "totalAmountFairValue": 25.8,
                    "weightedAverageCost": 25.8,
                    "breakdown": {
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
                            "amount": 25.8,
                            "weightedAverageCost": 25.8,
                            "fairValue": 25.8
                        },
                        "ETH": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "ETH",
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
- **URL:** `/api/v1/comprehensive-income`
- **Parameters:** 
  - `date`: 可以指定某一日的資料，例如: '2023-08-07'

**Response:**
```json
{
    "success": true,
    "code": "00000000",
    "reason": "ERROR_MESSAGE.SUCCESS",
    "data": {
        "id": "comprehensive_icome-1696464000_1696550399",
        "startDate": "2023-09-04T16:00:00.000Z",
        "endDate": "2023-10-04T16:00:00.000Z",
        "income": {
            "weightedAverageCost": 97.7902704,
            "details": {
                "transactionFee": {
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
                        },
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "spreadFee": {
                    "totalAmountFairValue": 95.6156,
                    "weightedAverageCost": 95.6156,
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
                            "amount": 95.6156,
                            "weightedAverageCost": 95.6156,
                            "fairValue": 95.6156
                        },
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "guaranteedStopFee": {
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
                        },
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "liquidationFee": {
                    "totalAmountFairValue": 2.1746704,
                    "weightedAverageCost": 2.1746704,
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
                            "amount": 2.1746704,
                            "weightedAverageCost": 2.1746704,
                            "fairValue": 2.1746704
                        },
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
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
                        },
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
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
                        },
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                }
            }
        },
        "costs": {
            "weightedAverageCost": 0,
            "details": {
                "technicalProviderFee": {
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
                        },
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "marketDataProviderFee": {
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
                        },
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                },
                "newCoinListingCost": {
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
                        },
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                }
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
                        },
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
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
                        },
                        "USD": {
                            "currencyType": "FIAT",
                            "name": "USD",
                            "amount": 0,
                            "weightedAverageCost": 0,
                            "fairValue": 0
                        }
                    }
                }
            }
        },
        "netProfit": 97.7902704
    }
}
```

### `/exchange-rates` API

**Request:**
- **Method:** GET
- **URL:** `/api/v1/exchange-rates`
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
