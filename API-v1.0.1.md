### `/balance_sheet` API

**Request:**
- **Method:** GET
- **URL:** `/api/v1/balance_sheet`
- **Parameters:** 
  - `date`: 可以指定某一日的資料，例如: '2023-08-23'

**Response:**
```json
{
    "success": true,
    "code": "00000000",
    "reason": "ERROR_MESSAGE.SUCCESS",
    "data": {
        "id": "balance_sheet-1701043200_1701129599",
        "date": "2023-11-26T16:00:00.000Z",
        "totalAssetsFairValue": 14998.069545262,
        "totalLiabilitiesAndEquityFairValue": 19925.876042336,
        "assets": {
            "totalAmountFairValue": 14998.069545262,
            "weightedAverageCost": 14069.646745262,
            "details": {
                "accountsReceivable": {
                    "totalAmountFairValue": 14998.069545262,
                    "weightedAverageCost": 14069.646745262,
                    "breakdown": {
                        "ETH": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "ETH",
                            "amount": 0,
                            "weightedAverageCost": "724.3794",
                            "fairValue": "583.4666"
                        },
                        "BTC": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "BTC",
                            "amount": 0,
                            "weightedAverageCost": "2967.484",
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
            "details": {}
        },
        "liabilities": {
            "totalAmountFairValue": 19809.326971936,
            "weightedAverageCost": 16762.929371936,
            "details": {
                "accountsPayable": {
                    "totalAmountFairValue": 18030.051642336,
                    "weightedAverageCost": 14983.654042336,
                    "breakdown": {
                        "ETH": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "ETH",
                            "amount": 0,
                            "weightedAverageCost": "1971.9217",
                            "fairValue": "1590.2021"
                        },
                        "BTC": {
                            "currencyType": "CRYPTOCURRENCY",
                            "name": "BTC",
                            "amount": 0,
                            "weightedAverageCost": "10015.2585",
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
                },
                "otherCapitalReserve": {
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
        "id": "cash_flow-1701043200_1701129599",
        "startDate": "2023-10-27T16:00:00.000Z",
        "endDate": "2023-11-26T16:00:00.000Z",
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
                "disposalOfCryptocurrencies": {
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
            "weightedAverageCost": 0,
            "details": {
                "cryptocurrenciesDepositedByCustomers": {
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
                "disposalOfCryptocurrenciesForNonCashConsideration": {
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
                "cryptocurrenciesReceivedFromCustomersAsTransactionFees": {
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
        "id": "comprehensive_icome-1701043200_1701129599",
        "startDate": "2023-10-27T16:00:00.000Z",
        "endDate": "2023-11-26T16:00:00.000Z",
        "income": {
            "weightedAverageCost": 0,
            "details": {
                "tradingFee": {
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
                "guaranteedStopLossFee": {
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
                "rebateExpenses": {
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
                "cryptocurrencyForexLosses": {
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
        "netProfit": 0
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
