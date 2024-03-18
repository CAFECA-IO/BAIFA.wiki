DOMAIN: https://baifa.io  
BASE URI: `/api/v1`

# Accounting Report

List:

- 001 - `GET /api/v1/balanceSheet`
- 002 - `GET /api/v1/cashFlow`
- 003 - `GET /app/v1/comprehensiveIncome`

## `/balance_sheet`

```
HTTP REQUEST : GET { projectName }/{ projectParams }/{ reportType }/
HTTP EXAMPLE : GET firstProject/TBDJH4gK8Lp0Z/balanceSheet/
```

```json
{
  "id": "first_report",
  "reportStartTime": "1702359779",
  "reportEndTime": "1702359781",
  "totalAssetsFairValue": "9900.99",
  "totalLiabilitiesAndEquityFairValue": "9900.99",
  "assets": {
    "totalAmountFairValue": "9900.99",
    "details": {
      "cryptocurrency": {
        "totalAmountFairValue": "9900.99",
        "breakdown": {
          "USDT": {
            "amount": "10001.0",
            "fairValue": "9900.99"
          },
          "ETH": {
            "amount": "0.0",
            "fairValue": "0.0"
          },
          "BTC": {
            "amount": "0.0",
            "fairValue": "0.0"
          }
        }
      },
      "cashAndCashEquivalent": {
        "totalAmountFairValue": "0.0",
        "breakdown": {
          "USD": {
            "amount": "0.0",
            "fairValue": "0.0"
          }
        }
      },
      "accountsReceivable": {
        "totalAmountFairValue": "0.0",
        "breakdown": {
          "USDT": {
            "amount": "0.0",
            "fairValue": "0.0"
          },
          "BTC": {},
          "ETH": {}
        }
      }
    }
  },
  "liabilities": {
    "totalAmountFairValue": "9890.1",
    "details": {
      "userDeposit": {
        "totalAmountFairValue": "9890.1",
        "breakdown": {
          "USDT": {
            "amount": "9990.0",
            "fairValue": "9890.1"
          },
          "USD": {
            "amount": "0.0",
            "fairValue": "0.0"
          },
          "ETH": {
            "amount": "0.0",
            "fairValue": "0.0"
          },
          "BTC": {
            "amount": "0.0",
            "fairValue": "0.0"
          }
        }
      },
      "accountsPayable": {
        "totalAmountFairValue": {},
        "breakdown": {
          "USDT": {
            "amount": {},
            "fairValue": {}
          },
          "USD": {
            "amount": {},
            "fairValue": {}
          },
          "BTC": {
            "amount": {},
            "fairValue": {}
          },
          "ETH": {
            "amount": {},
            "fairValue": {}
          }
        }
      }
    }
  },
  "equity": {
    "totalAmountFairValue": "10.89",
    "details": {
      "retainedEarning": {
        "totalAmountFairValue": "10.89",
        "breakdown": {
          "USDT": {
            "amount": "11.0",
            "fairValue": "10.89"
          },
          "ETH": {
            "amount": "0.0",
            "fairValue": "0.0"
          },
          "BTC": {
            "amount": "0.0",
            "fairValue": "0.0"
          },
          "USD": {
            "amount": "0.0",
            "fairValue": "0.0"
          }
        }
      },
      "otherCapitalReserve": {
        "fairValue": "0.0",
        "breakdown": {
          "USD": {
            "amount": "0.0",
            "fairValue": "0.0"
          },
          "USDT": {
            "amount": "0.0",
            "fairValue": "0.0"
          },
          "ETH": {
            "amount": "0.0",
            "fairValue": "0.0"
          },
          "BTC": {
            "amount": "0.0",
            "fairValue": "0.0"
          }
        }
      }
    }
  }
}
```

## `/cash-flow`

```
HTTP REQUEST : GET { projectName }/{ projectParams }/{ reportType }/
HTTP EXAMPLE : GET firstProject/TBDJH4gK8Lp0Z/balanceSheet/
```

```json
{
  "id": "first_report",
  "reportStartTime": "1702359779",
  "reportEndTime": "1702359781",
  "supplementalScheduleOfNonCashOperatingActivities": {
    "weightedAverageCost": "10101.01",
    "details": {
      "cryptocurrenciesPaidToCustomersForPerpetualContractProfits": {
        "weightedAverageCost": 0
      },
      "cryptocurrenciesDepositedByCustomers": {
        "weightedAverageCost": "10089.9",
        "breakdown": {
          "USDT": {
            "amount": "9990.0",
            "weightedAverageCost": "10089.9"
          },
          "ETH": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "BTC": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          }
        }
      },
      "cryptocurrenciesWithdrawnByCustomers": {
        "weightedAverageCost": "0.0",
        "breakdown": {
          "USDT": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "ETH": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "BTC": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          }
        }
      },
      "cryptocurrenciesPaidToSuppliersForExpenses": {
        "weightedAverageCost": "0.0",
        "breakdown": {
          "ETH": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "USDT": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "BTC": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          }
        }
      },
      "cryptocurrencyInflows": {
        "weightedAverageCost": "0.0",
        "breakdown": {
          "ETH": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "BTC": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "USDT": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          }
        }
      },
      "cryptocurrencyOutflows": {
        "weightedAverageCost": "0.0",
        "breakdown": {
          "ETH": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "BTC": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "USDT": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          }
        }
      },
      "purchaseOfCryptocurrenciesWithNonCashConsideration": {
        "weightedAverageCost": "0.0",
        "breakdown": {
          "ETH": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "BTC": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "USDT": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          }
        }
      },
      "disposalOfCryptocurrenciesForNonCashConsideration": {
        "weightedAverageCost": "0.0",
        "breakdown": {
          "ETH": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "BTC": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "USDT": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          }
        }
      },
      "cryptocurrenciesReceivedFromCustomersAsTransactionFees": {
        "weightedAverageCost": "11.11",
        "breakdown": {
          "USDT": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "ETH": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "BTC": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          }
        }
      }
    }
  },
  "otherSupplementaryItems": {
    "details": {
      "relatedToNonCash": {
        "cryptocurrenciesEndOfPeriod": {
          "weightedAverageCost": "10101.01"
        },
        "cryptocurrenciesBeginningOfPeriod": {
          "weightedAverageCost": "0.0"
        }
      },
      "relatedToCash": {
        "netIncreaseDecreaseInCashCashEquivalentsAndRestrictedCash": {
          "weightedAverageCost": "0.0"
        },
        "cryptocurrenciesBeginningOfPeriod": {
          "weightedAverageCost": 0
        },
        "cryptocurrenciesEndOfPeriod": {
          "weightedAverageCost": 0
        }
      }
    }
  },
  "operatingActivities": {
    "weightedAverageCost": "0.0",
    "details": {
      "cashDepositedByCustomers": {
        "weightedAverageCost": "0.0",
        "breakdown": {
          "USD": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          }
        }
      },
      "cashWithdrawnByCustomers": {
        "weightedAverageCost": "0.0",
        "breakdown": {
          "USD": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          }
        }
      },
      "purchaseOfCryptocurrencies": {
        "weightedAverageCost": "0.0"
      },
      "disposalOfCryptocurrencies": {
        "weightedAverageCost": "0.0"
      },
      "cashReceivedFromCustomersAsTransactionFee": {
        "weightedAverageCost": "0.0",
        "breakdown": {
          "USD": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          }
        }
      },
      "cashPaidToSuppliersForExpenses": {
        "weightedAverageCost": "0.0",
        "breakdown": {
          "USD": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          }
        }
      }
    }
  },
  "investingActivities": {
    "weightedAverageCost": "0.0"
  },
  "financingActivities": {
    "weightedAverageCost": "0.0",
    "details": {
      "proceedsFromIssuanceOfCommonStock": {
        "weightedAverageCost": "0.0"
      },
      "longTermDebt": {
        "weightedAverageCost": "0.0"
      },
      "shortTermBorrowings": {
        "weightedAverageCost": "0.0"
      },
      "paymentsOfDividends": {
        "weightedAverageCost": "0.0"
      },
      "treasuryStock": {
        "weightedAverageCost": "0.0"
      }
    }
  }
}
```

## `/comprehensive-income`

```
HTTP REQUEST : GET { projectName }/{ projectParams }/{ reportType }/
HTTP EXAMPLE : GET firstProject/TBDJH4gK8Lp0Z/balanceSheet/
```

```json
{
  "id": "first_report",
  "reportStartTime": "1702359779",
  "reportEndTime": "1702359781",
  "netProfit": "11.11",
  "income": {
    "weightedAverageCost": "0.0",
    "details": {
      "depositFee": {
        "weightedAverageCost": "11.11",
        "breakdown": {
          "USDT": {
            "amount": "11.0",
            "weightedAverageCost": "11.11"
          },
          "ETH": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "BTC": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "USD": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          }
        }
      },
      "withdrawalFee": {
        "weightedAverageCost": "0.0",
        "breakdown": {
          "USDT": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "ETH": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "BTC": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "USD": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          }
        }
      },
      "tradingFee": {
        "weightedAverageCost": "0.0",
        "breakdown": {
          "ETH": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "BTC": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "USDT": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "USD": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          }
        }
      }
    },
    "spreadFee": {
      "weightedAverageCost": "0.0",
      "breakdown": {
        "ETH": {
          "amount": "0.0",
          "weightedAverageCost": "0.0"
        },
        "BTC": {
          "amount": "0.0",
          "weightedAverageCost": "0.0"
        },
        "USDT": {
          "amount": "0.0",
          "weightedAverageCost": "0.0"
        },
        "USD": {
          "amount": "0.0",
          "weightedAverageCost": "0.0"
        }
      }
    },
    "liquidationFee": {
      "weightedAverageCost": "0.0",
      "breakdown": {
        "ETH": {
          "amount": "0.0",
          "weightedAverageCost": "0.0"
        },
        "BTC": {
          "amount": "0.0",
          "weightedAverageCost": "0.0"
        },
        "USDT": {
          "amount": "0.0",
          "weightedAverageCost": "0.0"
        },
        "USD": {
          "amount": "0.0",
          "weightedAverageCost": "0.0"
        }
      }
    },
    "guaranteedStopLossFee": {
      "weightedAverageCost": "0.0",
      "breakdown": {
        "ETH": {
          "amount": "0.0",
          "weightedAverageCost": "0.0"
        },
        "BTC": {
          "amount": "0.0",
          "weightedAverageCost": "0.0"
        },
        "USDT": {
          "amount": "0.0",
          "weightedAverageCost": "0.0"
        },
        "USD": {
          "amount": "0.0",
          "weightedAverageCost": "0.0"
        }
      }
    }
  },
  "costs": {
    "weightedAverageCost": "0.0",
    "details": {
      "technicalProviderFee": {
        "weightedAverageCost": "0.0",
        "breakdown": {
          "ETH": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "BTC": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "USDT": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "USD": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          }
        }
      },
      "marketDataProviderFee": {
        "weightedAverageCost": "0.0"
      },
      "newCoinListingCost": {
        "weightedAverageCost": "0.0"
      }
    }
  },
  "operatingExpenses": {
    "weightedAverageCost": "0.0",
    "details": {
      "salaries": "0.0",
      "rent": "0.0",
      "marketing": "0.0",
      "rebateExpenses": {
        "weightedAverageCost": "0.0",
        "breakdown": {
          "ETH": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "BTC": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "USDT": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "USD": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          }
        }
      }
    }
  },
  "financialCosts": {
    "weightedAverageCost": "0.0",
    "details": {
      "interestExpense": "0.0",
      "cryptocurrencyForexLosses": {
        "weightedAverageCost": "0.0",
        "breakdown": {
          "ETH": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "BTC": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "USDT": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "USD": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          }
        }
      },
      "fiatToCryptocurrencyConversionLosses": "0.0",
      "cryptocurrencyToFiatConversionLosses": "0.0",
      "fiatToFiatConversionLosses": "0.0"
    }
  },
  "otherGainLosses": {
    "weightedAverageCost": "0.0",
    "details": {
      "investmentGains": "0.0",
      "forexGains": "0.0",
      "cryptocurrencyGains": {
        "weightedAverageCost": "0.0",
        "breakdown": {
          "USDT": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "ETH": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "BTC": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          },
          "USD": {
            "amount": "0.0",
            "weightedAverageCost": "0.0"
          }
        }
      }
    }
  }
}
```

# Blockchain Explorer

List:

- 001 - `GET /app`
- 002 - `GET /app/suggestions?search_input=${searchInput}`
- 003 - `GET /app/search?search_input=${searchInput}`
- 004 - `GET /app/chains`
- 005 - `GET /app/chains/:chain_id`
- 006 - `GET /app/chains/:chain_id/blocks?start_date=${startTimestamp}&end_date=${endTimestamp}`
- 007 - `GET /app/chains/:chain_id/blocks/:block_id`
- 008 - `GET /app/chains/:chain_id/blocks/:block_id/transactions`
- 009 - `GET /app/chains/:chain_id/transactions`
- 010 - `GET /app/chains/:chain_id/transactions/:transaction_id`
- 011 - `GET /app/chains/:chain_id/addresses/:address_id`
- 012 - `GET /app/chains/:chain_id/addresses/:address_id/reviews`
- 013 - `GET /app/chains/:chain_id/addresses/:address_id/red_flags`
- 014 - `GET /app/chains/:chain_id/addresses/:address_id/interactions?type=address`
- 015 - `GET /app/chains/:chain_id/contracts/:contract_id`
- 016 - `GET /app/chains/:chain_id/evidence/:evidence_id`
- 017 - `GET /app/currencies`
- 018 - `GET /app/currencies/:currency_id`
- 019 - `GET /app/currencies/:currency_id/red_flags`
- 020 - `GET /app/blacklist`
- 021 - `GET /app/red_flags`
- 022 - `GET /app/red_flags/:red_flag_id`
- 023 - `GET /app/chains/:chain_id/addresses/:address_id/transactions`
- 024 - `GET /app/chains/:chain_id/addresses/:address_id/produced_blocks`
- 025 - `GET /app/chains/:chain_id/contracts/:contract_id/transactions`
- 026 - `GET /app/chains/:chain_id/evidence/:evidence_id/transactions`
- 027 - `GET /app/chains/:chain_id/addresses/:address_id/review_list`
- 028 - `GET /app/currencies/:currency_id/top100Holders`
- 029 - `GET /app/chains/:chain_id/addresses/:address_id/transactions/suggestions`
- 030 - `GET /app/currencies/:currency_id/transactions`
- 031 - `GET /app/chains/:chain_id/evidence/:evidence_id/balance_sheet`
- 032 - `GET /app/chains/:chain_id/evidence/:evidence_id/comprehensive_income`
- 033 - `GET /app/chains/:chain_id/evidence/:evidence_id/cash_flow`

## 001 - Homepage Data

HTTP Request: `GET /app`

Parameters: none

Request Example: `GET /app`

Response Example:

```json
{
  "chains": 5,
  "cryptoCurrencies": 5,
  "blackList": 7
}
```

## 002 - Search suggestions (關鍵字提示)

HTTP Request: `GET /app/suggestions`

Parameters:

| name         | type   | required | default |
| ------------ | ------ | -------- | ------- |
| search_input | string | TRUE     | null    |

<!-- notionvc: abfc7f96-8360-40c4-879e-543b7efcd65e -->

Request Example: `GET /app/suggestions?search_input=11`

Response Example:

```json
{
  "suggestions": ["110029", "113248", "114007", "115588"]
}
```

## 003 - Search Result

HTTP Request: `GET /app/search`

Parameters:

| name         | type        | required | default        |
| ------------ | ----------- | -------- | -------------- |
| search_input | string      | TRUE     | null           |
| page         | number      | FALSE    | 1              |
| offset       | number      | FALSE    | 10             |
| sort         | string      | FALSE    | null           |
| type         | ISearchType | FALSE    | SearchType.ALL |
| start_date   | number      | FALSE    | null           |
| end_date     | number      | FALSE    | null           |

<!-- notionvc: 04d39d66-a923-4fa2-8625-f0a9f896d4a0 -->

Request Example: `GET /app/search?search_input=0x044&start_date=&end_date=&order=desc&page=1&offset=10&type=ALL`

Response Example:

```json
{
  "type": "ALL",
  "count": 6,
  "totalPage": 1,
  "data": [
    {
      "type": "TRANSACTION",
      "data": {
        "id": "4756",
        "chainId": "8017",
        "createdTimestamp": 1709278496,
        "hash": "0x044ab1bf407a375b0de6e4a41d8f87330fd88bb975b2eece3f80c0831b619033"
      }
    },
    {
      "type": "TRANSACTION",
      "data": {
        "id": "4654",
        "chainId": "8017",
        "createdTimestamp": 1709262623,
        "hash": "0x044098eb43777dd6b16df8aaa156b1a8414ec2a89bbc1e022e2dc3076b8d3c52"
      }
    },
    {
      "type": "CONTRACT",
      "data": {
        "id": "1052",
        "chainId": "8017",
        "createdTimestamp": 1702616831,
        "contractAddress": "0x044f9b94eb9b4149300b91702c346f26137b7c20"
      }
    },
    {
      "type": "BLACKLIST",
      "data": {
        "id": "12",
        "chainId": "8017",
        "createdTimestamp": 1709534490,
        "address": "0x044f9b94eb9b4149300b91702c346f26137b7c20",
        "targetType": "contract",
        "latestActiveTime": 0,
        "tagName": "Mixer"
      }
    },
    {
      "type": "BLACKLIST",
      "data": {
        "id": "7",
        "chainId": "8017",
        "createdTimestamp": 1708579600,
        "address": "0x044f9b94eb9b4149300b91702c346f26137b7c20",
        "targetType": "contract",
        "latestActiveTime": 0,
        "tagName": "Mixer"
      }
    },
    {
      "type": "BLACKLIST",
      "data": {
        "id": "3",
        "chainId": "8017",
        "createdTimestamp": 1702589400,
        "address": "0x044f9b94eb9b4149300b91702c346f26137b7c20",
        "targetType": "contract",
        "latestActiveTime": 0,
        "tagName": "Mixer"
      }
    }
  ]
}
```

## 004 - Get data from chains

HTTP Request: `GET /app/chains`

Parameters: none

Request Example: `GET /app/chains`

Response Example:

```json
[
  {
    "chainId": "eth",
    "chainName": "Ethereum",
    "blocks": 56789,
    "transactions": 123456
  },
  {
    "chainId": "bit",
    "chainName": "Bitcoin",
    "blocks": 67890,
    "transactions": 987654
  },
  {
    "chainId": "isun",
    "chainName": "iSunCloud",
    "blocks": 17313,
    "transactions": 917361
  },
  {
    "chainId": "usdt",
    "chainName": "Tether",
    "blocks": 34567,
    "transactions": 567890
  },
  {
    "chainId": "bnb",
    "chainName": "Binance",
    "blocks": 45678,
    "transactions": 789012
  }
  // ... other chains
]
```

## 005 - Get all data from a chain

HTTP Request: `GET /app/chains/:chain_id`

Parameters: none

Request Example: `GET /app/chains/isun`

Response Example:

```json
{
  "chainId": "isun",
  "chainName": "iSunCloud"
}
```

## 006 - Get all blocks data from a chain / Get period blocks data from a chain

HTTP Request:`GET /app/chains/:chain_id/blocks`

Parameters:
| name | type | required | default |
| --- | --- | --- | --- |
| page | number | true | 1 |
| sort | string | false | null |
| search | string | false | null |
| start_date | number | false | null |
| end_date | number | false | null |

Request Example:
`GET /app/chains/8017/block?page=3&sort=SORTING.OLDEST&search=243&start_date=1706803200&end_date=1707494399.999`

Response Example:

```json
{
  "blocks": [
    {
      "id": "383250",
      "chainId": "8017",
      "createdTimestamp": 1707408010,
      "stability": "HIGH",
      "miner": "0x1f6f37e92ac9ed2292144d0a12e6d8f9b0d2d25b",
      "reward": 1,
      "unit": "ISC"
    },
    {
      "id": "383251",
      "chainId": "8017",
      "createdTimestamp": 1707408038,
      "stability": "HIGH",
      "miner": "0x1f6f37e92ac9ed2292144d0a12e6d8f9b0d2d25b",
      "reward": 1,
      "unit": "ISC"
    },
    {
      "id": "383252",
      "chainId": "8017",
      "createdTimestamp": 1707408046,
      "stability": "HIGH",
      "miner": "0x048adee1b0e93b30f9f7b71f18b963ca9ba5de3b",
      "reward": 1,
      "unit": "ISC"
    },
    {
      "id": "383253",
      "chainId": "8017",
      "createdTimestamp": 1707408052,
      "stability": "HIGH",
      "miner": "0x048adee1b0e93b30f9f7b71f18b963ca9ba5de3b",
      "reward": 1,
      "unit": "ISC"
    },
    {
      "id": "383254",
      "chainId": "8017",
      "createdTimestamp": 1707408077,
      "stability": "HIGH",
      "miner": "0x1f6f37e92ac9ed2292144d0a12e6d8f9b0d2d25b",
      "reward": 1,
      "unit": "ISC"
    },
    {
      "id": "383255",
      "chainId": "8017",
      "createdTimestamp": 1707408086,
      "stability": "HIGH",
      "miner": "0x1f6f37e92ac9ed2292144d0a12e6d8f9b0d2d25b",
      "reward": 1,
      "unit": "ISC"
    },
    {
      "id": "383256",
      "chainId": "8017",
      "createdTimestamp": 1707408097,
      "stability": "HIGH",
      "miner": "0x048adee1b0e93b30f9f7b71f18b963ca9ba5de3b",
      "reward": 1,
      "unit": "ISC"
    },
    {
      "id": "383257",
      "chainId": "8017",
      "createdTimestamp": 1707408098,
      "stability": "HIGH",
      "miner": "0x1f6f37e92ac9ed2292144d0a12e6d8f9b0d2d25b",
      "reward": 1,
      "unit": "ISC"
    },
    {
      "id": "383258",
      "chainId": "8017",
      "createdTimestamp": 1707408101,
      "stability": "HIGH",
      "miner": "0x1f6f37e92ac9ed2292144d0a12e6d8f9b0d2d25b",
      "reward": 1,
      "unit": "ISC"
    },
    {
      "id": "383259",
      "chainId": "8017",
      "createdTimestamp": 1707408105,
      "stability": "HIGH",
      "miner": "0x1f6f37e92ac9ed2292144d0a12e6d8f9b0d2d25b",
      "reward": 1,
      "unit": "ISC"
    }
  ],
  "totalPages": 5454
}
```

## 007 - Get a block data from a chain

HTTP Request: `GET /app/chains/:chain_id/blocks/:block_id`

Parameters: none

Request Example: `GET /app/chains/isun/blocks/230021`

Response Example:

```json
{
  "id": "230021",
  "chainId": "isun",
  "stability": "HIGH", //"MEDIUM" | "HIGH" | "LOW"
  "createdTimestamp": 1679978900,
  "managementTeam": ["Alice", "Bob", "Charlie"],
  "transactionCount": 25,
  "miner": "0x1234567890",
  "reward": 2.5,
  "uint": "isun",
  "size": 3523, //bytes
  "previousBlockId": "230020",
  "nextBlockId": "230022"
}
```

## 008 - Transaction List from a block

HTTP Request: `GET /app/chains/:chain_id/blocks/:block_id/transactions`

Parameters:
| name | type | required | default |
| --- | --- | --- | --- |
| page | number | true | 1 |
| sort | string | false | null |
| search | string | false | null |
| start_date | number | false | null |
| end_date | number | false | null |

Request Example: `GET /app/chains/8017/block/80802/transactions?page=1&sort=SORTING.NEWEST&search=0x`

Response Example:

```json
[
  "transactions": [
    {
      "id": "0x0abc622f41379eaf2bd8846b5a5f5688848863192d899c8021af1ebc92a39f3c",
      "chainId": "8017",
      "createdTimestamp": 1703573042,
      "type": "Create contract",
      "status": "Success"
    },
    {
      "id": "0xf540c41ed82ba27f0dba445eda51e729554bf5cb216c442cf3141cd56525c509",
      "chainId": "8017",
      "createdTimestamp": 1703573042,
      "type": "Evidence",
      "status": "Success"
    }
  ],
  "totalPages": 1
]
```

## 009 - Get all transactions data from a chain / Get period transactions data from a chain / Transaction History from Addresses

HTTP Request:

1. 回傳預設最新一段時間區間內的 transactions data:

   `GET /app/chains/:chain_id/transactions`

2. 根據地址回傳交易歷史清單:

   `GET /app/chains/:chain_id/transactions?address=${address1},${address2},...`

Parameters:
| name | type | required | default |
| --- | --- | --- | --- |
| page | number | true | 1 |
| sort | string | false | null |
| search | string | false | null |
| start_date | number | false | null |
| end_date | number | false | null |
| address | string | false | null |

Request Example:
`GET /app/chains/8017/transactions?page=1&sort=SORTING.NEWEST&search=0345&start_date=1703174400&end_date=1704124799.999`

Response Example:

```json
{
  "transactions": [
    {
      "id": "930071",
      "chainId": "isun",
      "createdTimestamp": 1607957394,
      "type": "Crypto Currency",
      "status": "SUCCESS"
    },
    {
      "id": "930072",
      "chainId": "isun",
      "createdTimestamp": 1679978900,
      "type": "Evidence",
      "status": "FAILED"
    },
    {
      "id": "930073",
      "chainId": "usdt",
      "createdTimestamp": 1680176231,
      "type": "NFT",
      "status": "PENDING"
    }
  ],
  "totalPages": 30
}
```

## 010 - Get a transaction data from a chain

HTTP Request: `GET /app/chains/:chain_id/transactions/:transaction_id`

Parameters: none

Request Example: `GET /app/chains/isun/transactions/930071`

Response Example:

```json
{
  "id": "930071",
  "hash": "0xE47Dcf8aF9829AD3c4E31409eB6ECfecd046d1BD",
  "type": "NFT",
  "status": "PROCESSING",
  "chainId": "isun",
  "blockId": "230021",
  "createdTimestamp": 1688342795,
  "from": [{ "type": "address", "address": "130294" }],
  "to": [{ "type": "contract", "address": "310071" }],
  "evidenceId": "530029",
  "value": 0.01,
  "fee": 0.01,
  "unit": "ETH",
  "flaggingRecords": [
    {
      "redFlagId": "1378976701",
      "redFlagType": "RED_FLAG_DETAIL_PAGE.FLAG_TYPE_LARGE_DEPOSIT"
    }
  ]
}
```

## 011 - Get an address brief from a chain

HTTP Request: `GET /app/chains/:chain_id/addresses/:address_id`

Parameters: none

Request Example: `GET /app/chains/btc/addresses/110132`

Response Example:

```json
{
  "id": "110132",
  "type": "address",
  "address": "0x2775D3190693fEc256d156f9f74Cd8843A79",
  "chainId": "btc",
  "score": 2.8,
  "createdTimestamp": 1680827461,
  "latestActiveTime": 1682935384,
  "flaggingCount": 23,
  "riskLevel": "MEDIUM_RISK",
  "publicTag": ["PUBLIC_TAG.UNKNOWN_USER"]
}
```

## 012 - Reviews of an address

HTTP Request: `GET /app/chains/:chain_id/addresses/:address_id/reviews`

Parameters:

| name | type   | required | default |
| ---- | ------ | -------- | ------- |
| sort | string | FALSE    | null    |

<!-- notionvc: 4e32c05d-a35f-496f-9754-285e92dc1ea6 -->

Request Example: `GET /app/chains/btc/addresses/115588/reviews?order=asc`

Response Example:

```json
{
  "id": "115588",
  "address": "0x2775D3190693fEc256d156f9f74Cd8843A79",
  "score": 2.8,
  "reviewData": [
    {
      "id": "T99283100001",
      "chainId": "eth",
      "createdTimestamp": 1675289690,
      "authorAddress": "392801",
      "content": "This is a review",
      "stars": 3
    },
    {
      "id": "T99283100002",
      "transactionId": "992831",
      "chainId": "eth",
      "createdTimestamp": 1675351393,
      "authorAddress": "331824",
      "content": "This is a review",
      "stars": 2
    },
    {
      "id": "T93823000002",
      "chainId": "eth",
      "createdTimestamp": 1679589352,
      "authorAddress": "327923",
      "content": "This is a review",
      "stars": 5
    },
    {
      "id": "T98139400002",
      "chainId": "eth",
      "createdTimestamp": 1684378204,
      "authorAddress": "322372",
      "content": "This is a review",
      "stars": 1
    }
  ],
  "totalPages": 12
}
```

## 013 - Get red flags data from an Address

HTTP Request: `GET /app/chains/:chain_id/addresses/:address_id/red_flags`

Parameters:

| name       | type   | required | default |
| ---------- | ------ | -------- | ------- |
| page       | number | FALSE    | 1       |
| offset     | number | FALSE    | 10      |
| sort       | string | FALSE    | null    |
| search     | string | FALSE    | null    |
| start_date | number | FALSE    | null    |
| end_date   | number | FALSE    | null    |
| type       | string | FALSE    | null    |

<!-- notionvc: 2d707eb7-0122-4973-b140-8621be062ddf -->

Request Example: `GET /app/chains/btc/addresses/115588/red_flags?search=0x2390b5b1da7a78266111143d503d50c4636f5680&start_date=&end_date=&order=desc&page=1&offset=10&type=With%20Black%20List`

Response Example:

```json
{
  "redFlagCount": 1,
  "totalPage": 1,
  "redFlagData": [
    {
      "id": "1",
      "chainId": "8017",
      "addressId": "0x048adee1b0e93b30f9f7b71f18b963ca9ba5de3b",
      "redFlagType": "With Black List",
      "createdTimestamp": 1706995149,
      "interactedAddresses": [
        {
          "id": "0x048adee1b0e93b30f9f7b71f18b963ca9ba5de3b",
          "chainId": "8017"
        },
        {
          "id": "0x2390b5b1da7a78266111143d503d50c4636f5680",
          "chainId": "8017"
        }
      ]
    }
  ],
  "allRedFlagTypes": ["With Black List", "Large Withdraw", "With Gambling Site", "Multiple Withdraw", "Multiple Receives"]
}
```

## 014 - Interactions from an address

HTTP Request: `GET /app/chains/:chain_id/addresses/:address_id/interactions?type=address`

Parameters: `type` - required\* (value: all(default) | address | contract)

Request Example:

`GET /app/chains/isun/addresses/130294/interactions?type=address`

Response Example:

```json
[
  {
    "id": "122134",
    "type": "address",
    "chainId": "eth",
    "publicTag": ["PUBLIC_TAG.UNKNOWN_USER"],
    "createdTimestamp": 167823123,
    "transactionCount": 2
  },
  {
    "id": "129381",
    "type": "address",
    "chainId": "eth",
    "publicTag": ["PUBLIC_TAG.UNKNOWN_USER"],
    "createdTimestamp": 167538231,
    "transactionCount": 3
  },
  {
    "id": "322738",
    "type": "contract",
    "chainId": "eth",
    "publicTag": ["PUBLIC_TAG.UNKNOWN_USER"],
    "createdTimestamp": 1678273194,
    "transactionCount": 2
  },
  {
    "id": "324472",
    "type": "contract",
    "chainId": "eth",
    "publicTag": ["PUBLIC_TAG.UNKNOWN_USER"],
    "createdTimestamp": 1681310427,
    "transactionCount": 1
  }
  //...
]
```

## 015 - Get a contract data from a chain

HTTP Request: `GET /app/chains/:chain_id/contracts/:contract_id`

Parameters: none

Request Example: `GET /app/chains/isun/contracts/330029`

Response Example:

```json
{
  "id": "330029",
  "type": "contract",
  "contractAddress": "0xA9D1e08C7793af67e9d92fe308d5697FB81d3E43",
  "chainId": "isun",
  "creatorAddressId": "130008",
  "createdTimestamp": 1688341795,
  "sourceCode": "",
  "publicTag": ["PUBLIC_TAG.UNKNOWN_USER"]
}
```

## 016 - Get evidence data from a chain

HTTP Request: `GET /app/chains/:chain_id/evidence/:evidence_id`

Parameters: none

Request Example: `GET /app/chains/btc/evidence/510071`

Response Example:

```json
{
  "id": "510071",
  "chainId": "btc",
  "evidenceAddress": "0x2326ce42a513a427a1ab5045a684e0a8ee8e96a13",
  "state": "Active",
  "creatorAddressId": "114007",
  "createdTimestamp": 1687103913,
  "content": "",
  "transactionHistoryData": [
    {
      "id": "915024",
      "chainId": "btc",
      "createdTimestamp": 1682817342,
      "from": [
        { "type": "address", "address": "114007" }
        // FIXME:address like 0x356f9537631A773Ab9069fEc25f74Cd884132776
      ],
      "to": [
        { "type": "contract", "address": "311382" }
        // FIXME:address like 0x356f9537631A773Ab9069fEc25f74Cd884132776
      ],
      "status": "SUCCESS"
    },
    {
      "id": "912299",
      "chainId": "btc",
      "createdTimestamp": 1684029313,
      "from": [
        { "type": "address", "address": "110132" }
        // FIXME:address like 0x356f9537631A773Ab9069fEc25f74Cd884132776
      ],
      "to": [
        { "type": "contract", "address": "310683" }
        // FIXME:address like 0x356f9537631A773Ab9069fEc25f74Cd884132776
      ],
      "status": "FAILED"
    }
    //...
  ]
}
```

## 017 - Get data from currencies

HTTP Request:

1. `GET /app/currencies`
2. `GET /app/currencies?page=1&sort=asc&search=&type=`

Parameters: none

Request Example: `GET /app/currencies?page=1&sort=asc&search=&type=`

Response Example:

```json
{
  "currencies": [
    {
      "currencyId": "0x0000000000000000000000000000000000000000",
      "currencyName": "iSunCoin",
      "rank": 0,
      "riskLevel": "Normal"
    },
    {
      "currencyId": "0xc035f74413c02433cabef9fe072d35f8f2f1cac6",
      "currencyName": "iSunCoin HKD",
      "rank": 0,
      "riskLevel": "Normal"
    }
    // ... other currencies
  ],
  "totalPages": 1,
  "currencyTypes": ["iSunCoin", "iSunCoin HKD", "iSunCoin JPY", "iSunCoin TWD", "iSunCoin USD"]
}
```

## 018 - Get data from a currency

HTTP Request: `GET /app/currencies/:currency_id`

Parameters: none

Request Example: `GET /app/currencies/btc`

Response Example:

```json
{
  "currencyId": "0x0000000000000000000000000000000000000000",
  "currencyName": "iSunCoin",
  "chainId": "8017",
  "rank": 0,
  "holderCount": 0,
  "price": 0,
  "volumeIn24h": 0,
  "unit": "ISC",
  "totalAmount": "605,414.000000000000000000",
  "totalTransfers": 16,
  "flagging": [],
  "flaggingCount": 0,
  "riskLevel": "Normal",
  "transactionHistoryData": [
    {
      "id": "0x4507de0220ac5aaba6502acaadfaf8eade04a7900188de50e75bd7e894d69596",
      "chainId": "8017",
      "createdTimestamp": 1702615885,
      "from": [
        {
          "type": "address",
          "address": "0x048adee1b0e93b30f9f7b71f18b963ca9ba5de3b"
        }
      ],
      "to": [
        {
          "type": "address",
          "address": "0x87b966e36cc1f3a2b855ffff904f6f6acaaec1db"
        }
      ],
      "type": "Crypto Currency",
      "status": "Success"
    }
    // ... other transactions
  ]
}
```

## 019 - Get red flags data from a currency

HTTP Request: `GET /app/currencies/:currency_id/red_flags`

Parameters: none

Request Example:
`GET /app/currencies/btc/red_flags`

Response Example:

```json
[
  {
    "id": "4",
    "chainId": "8017",
    "chainName": "iSunCoin",
    "redFlagType": "With Gambling Site",
    "createdTimestamp": 1708568924
  },
  {
    "id": "2",
    "chainId": "8017",
    "chainName": "iSunCoin",
    "redFlagType": "With Mixing Service",
    "createdTimestamp": 1708368924
  },
  {
    "id": "1",
    "chainId": "8017",
    "chainName": "iSunCoin",
    "redFlagType": "Multiple Receives",
    "createdTimestamp": 1707954536
  }
  // ... other red flags
]
```

## 020 - Get data from blacklist

HTTP Request:

1. `GET /app/blacklist`
2. `GET /app/blacklist?page=1&sort=SORTING.NEWEST&search=&tag=`

Parameters: page / sort / search / tag

Request Example: `GET /app/blacklist`

Response Example:

```json
{
  "blacklist": [
    {
      "id": "2",
      "chainId": "8017",
      "createdTimestamp": 1702579473,
      "address": "0x2390b5b1da7a78266111143d503d50c4636f5680",
      "tagName": "Thief",
      "targetType": "address",
      "latestActiveTime": 1709278572
    },
    {
      "id": "5",
      "chainId": "8017",
      "createdTimestamp": 1704379473,
      "address": "0x048adee1b0e93b30f9f7b71f18b963ca9ba5de3b",
      "tagName": "Hacker",
      "targetType": "address",
      "latestActiveTime": 1708056329
    },
    {
      "id": "3",
      "chainId": "8017",
      "createdTimestamp": 1702589400,
      "address": "0x044f9b94eb9b4149300b91702c346f26137b7c20",
      "tagName": "Mixer",
      "targetType": "contract",
      "latestActiveTime": 1702616831
    }
    // ...other blacklisted addresses
  ],
  "totalPages": 3,
  "tagNameOptions": ["Thief", "Mixer", "Hacker"]
}
```

## 021 - Get all red flags data

HTTP Request:

- `GET /app/red_flags`
- `GET /app/red_flags?page=1&sort=SORTING.NEWEST&search=&flag=&start_date=0&end_date=0`

Parameters: `page`, `sort`, `search`, `flag`, `start_date` (timestamp in sec), `end_date` (timestamp in sec)

Request Example:

- `GET /app/red_flags`

Response Example:

```json
{
  "redFlagData": [
    {
      "id": "15",
      "chainId": "8017",
      "chainName": "iSunChain",
      "redFlagType": "Multiple Receives",
      "createdTimestamp": 1709198364
    }
    // ... other red flags
  ],
  "totalPages": 3,
  "allRedFlagTypes": [
    "With Black List",
    "With Mixing Service",
    "Large Withdraw",
    "With Gambling Site",
    "Large Deposit",
    "Multiple Receives",
    "Multiple Withdraw"
  ],
  "redFlagTypeCodeMeaningObj": {
    "0": "Multiple Transfer",
    "1": "Multiple Receives",
    "2": "Large Deposit",
    "3": "With Mixing Service",
    "4": "Multiple Withdraw",
    "5": "With Gambling Site",
    "6": "Large Withdraw",
    "7": "With Black List",
    "8": "With Darknet",
    "9": "Large Transfer"
  }
}
```

## 022 - Get data from a red flag

HTTP Request: `GET /app/red_flags/:red_flag_id`

Parameters: none

Request Example: `GET /app/red_flags/140050038`

Response Example:

```json
{
  "id": "140050038",
  "chainId": "usdt",
  "chain_name": "iSunChain",
  "redFlagType": "RED_FLAG_DETAIL_PAGE.FLAG_TYPE_MULTIPLE_WITHDRAW",
  "createdTimestamp": 1686579200,
  "interactedAddresses": [
    {
      "id": "122134",
      "chainId": "eth"
    },
    {
      "id": "134325",
      "chainId": "usdt"
    }
  ],
  "totalAmount": 100,
  "unit": "USDT",
  "transactionHistoryData": [
    {
      "id": "918402",
      "chainId": "btc",
      "createdTimestamp": 1686579229,
      "from": [{ "type": "address", "address": "912299" }],
      "to": [{ "type": "contract", "address": "110132" }],
      "status": "SUCCESS"
    },
    {
      "id": "912299",
      "chainId": "btc",
      "createdTimestamp": 1687860718,
      "from": [{ "type": "address", "address": "110132" }],
      "to": [{ "type": "contract", "address": "310683" }],
      "status": "PENDING"
    }
    //...
  ]
}
```

## 023 - Get transaction history related to the address

HTTP Request: `GET /app/chains/:chain_id/addresses/:address_id/transactions`

Parameters:

| name       | type   | required | default |
| ---------- | ------ | -------- | ------- |
| page       | number | FALSE    | 1       |
| offset     | number | FALSE    | 10      |
| sort       | string | FALSE    | null    |
| search     | string | FALSE    | null    |
| start_date | number | FALSE    | null    |
| end_date   | number | FALSE    | null    |

<!-- notionvc: a59cce12-6fb5-4980-a671-be59594c7f9c -->

Request Example: `GET /app/chains/btc/addresses/110132/transactions?order=desc&page=1&offset=10&search=7aa&start_date=1707840000&end_date=1708099199.999`

Response Example:

```json
{
  "id": "110132",
  "type": "address",
  "address": "0x2775D3190693fEc256d156f9f74Cd8843A79",
  "chainId": "btc",
  "interactedAddressCount": 3,
  "interactedContactCount": 2,
  "transactionHistoryData": [
    {
      "id": "918402",
      "chainId": "btc",
      "createdTimestamp": 1679978987,
      "from": [{ "type": "address", "address": "114007" }],
      "to": [{ "type": "contract", "address": "110132" }],
      "type": "Evidence",
      "status": "SUCCESS"
    },
    {
      "id": "912299",
      "chainId": "btc",
      "createdTimestamp": 1687909392,
      "from": [{ "type": "address", "address": "110132" }],
      "to": [{ "type": "contract", "address": "310683" }],
      "type": "Evidence",
      "status": "FAILED"
    }
    //...
  ],
  "transactionCount": 22222,
  "totalPages": 2223
}
```

## 024 - Get block produced by the address

HTTP Request: `GET /app/chains/:chain_id/addresses/:address_id/produced_blocks`

Parameters:

| name       | type   | required | default |
| ---------- | ------ | -------- | ------- |
| page       | number | FALSE    | 1       |
| offset     | number | FALSE    | 10      |
| sort       | string | FALSE    | null    |
| search     | string | FALSE    | null    |
| start_date | number | FALSE    | null    |
| end_date   | number | FALSE    | null    |

<!-- notionvc: d0e31a81-607b-482a-ad20-3742deb7a25d -->

Request Example: `GET /app/chains/btc/addresses/110132/produced_blocks?order=desc&page=1&offset=10&search=436662&start_date=1707926400&end_date=1708099199.999`

Response Example:

```json
{
  "id": "110132",
  "type": "address",
  "address": "0x2775D3190693fEc256d156f9f74Cd8843A79",
  "chainId": "btc",
  "blockProducedData": [
    {
      "id": "217328",
      "createdTimestamp": 1678940724,
      "stability": "MEDIUM",
      "reward": 2.4,
      "uint": "btc"
    },
    {
      "id": "217329",
      "createdTimestamp": 1684176283,
      "stability": "LOW",
      "reward": 2.4,
      "uint": "btc"
    }
    //...
  ],
  "blockCount": 123456789,
  "totalPages": 12345679
}
```

## 025 - Get transaction history related to the contract

HTTP Request: `GET /app/chains/:chain_id/contracts/:contract_id/transactions`

Parameters:
| name | type | required | default |
| --- | --- | --- | --- |
| page | number | true | 1 |
| sort | string | false | null |
| search | string | false | null |
| start_date | number | false | null |
| end_date | number | false | null |

Request Example: `GET /app/chains/8017/contracts/0xff8662d2998c372611d1c541c6ebf638f872c1a0/transactions?page=1&sort=SORTING.OLDEST&search=00&start_date=1706112000&end_date=1706284799`

Response Example:

```json
{
  "transactions": [
    {
      "id": "0x0c0cb8c17d0f682705d4aab4c50546b123a39d850ac44500172c480e4be468e4",
      "chainId": "8017",
      "createdTimestamp": 1706259947,
      "from": [
        {
          "type": "address",
          "address": "0x2390b5b1da7a78266111143d503d50c4636f5680"
        }
      ],
      "to": [
        {
          "type": "contract",
          "address": "0x2390b5b1da7a78266111143d503d50c4636f5680"
        }
      ],
      "type": "Evidence",
      "status": "Success"
    }
  ],
  "totalPages": 1,
  "transactionCount": 9
}
```

## 026 - Get transaction history related to the evidence

HTTP Request: `GET /app/chains/:chain_id/evidence/:evidence_id/transactions`

Parameters:
| name | type | required | default |
| --- | --- | --- | --- |
| page | number | true | 1 |
| sort | string | false | null |
| search | string | false | null |
| start_date | number | false | null |
| end_date | number | false | null |

Request Example: `GET /app/chains/8017/evidence/d18e924434d2adf969e0f1ffa16b3c9312976012/transactions?page=1&sort=SORTING.NEWEST&search=89&start_date=1706889600&end_date=1707580799`

Response Example:

```json
{
  "transactions": [
    {
      "id": "0xa29b3a7d6cbf02239f8c7ba0b8ea5ed067a22749ce9e8057be5d10543641669a",
      "chainId": "8017",
      "createdTimestamp": 1703568734,
      "from": [
        {
          "type": "address",
          "address": "0x2390b5b1da7a78266111143d503d50c4636f5680"
        }
      ],
      "to": [
        {
          "type": "contract",
          "address": "0x2390b5b1da7a78266111143d503d50c4636f5680"
        }
      ],
      "type": "Evidence",
      "status": "Success"
    }
  ],
  "totalPages": 1,
  "transactionCount": 1
}
```

## 027 - Get review list related to the address

HTTP Request: `GET /app/chains/:chain_id/addresses/:address_id/review_list`

Parameters:

| name   | type   | required | default |
| ------ | ------ | -------- | ------- |
| page   | number | FALSE    | 1       |
| offset | number | FALSE    | 10      |
| sort   | string | FALSE    | null    |

<!-- notionvc: 75ae5273-e4b1-4d82-8586-eec07415f2d7 -->

Request Example: `GET /app/chains/8017/addresses/0x1234/review_list?order=asc&page=1&offset=10`

Response Example:

```json
[
  {
    "id": "T93130200001",
    "chainId": "eth",
    "createdTimestamp": 1689352795,
    "authorAddress": "324801",
    "content": "This is a review",
    "stars": 3
  },
  {
    "id": "T93130200002",
    "chainId": "eth",
    "createdTimestamp": 1689352795,
    "authorAddress": "3248012",
    "content": "This is a review",
    "stars": 5
  }
]
```

## 028 - Get 100 top holders of a currency

HTTP Request: `GET /app/currencies/:currency_id/top100Holders?page=1&search=`

Parameters: currency_id, page, search

Request Example:
`GET /app/currencies/0x0000000000000000000000000000000000000000/top100Holders?page=1&search=`

Response Example:

```json
{
  "holdersData": [
    {
      "addressId": "0xd26b3236c4f4e6df16b41eecf18a1c573abdb75e",
      "holdingAmount": "19.999903801999551076",
      "holdingPercentage": "0.00",
      "holdingBarWidth": 0,
      "publicTag": ["Unknown User"]
    }
    // ... other top 100 holders
  ],
  "totalPages": 10
}
```

## 029 - Get suggestions for transactions hash of certain address

HTTP Request: `GET /app/chains/:chain_id/addresses/:address_id/transactions/suggestions`

Parameters:

| name         | type   | required | default |
| ------------ | ------ | -------- | ------- |
| search_input | string | TRUE     | null    |

Request Example: `GET /app/chains/8017/addresses/0x048adee1b0e93b30f9f7b71f18b963ca9ba5de3b/transactions/suggestions?search_input=0x61`

Response Example:

```json
{
  "suggestions": [
    "0x6132511f440e613b03c8db1a23be70de7105cd4382d96d2be2c16bec6bfa0459",
    "0x61e390d872b02a0991501367980c6df07d501cd328354c950ebc1992150f7198"
  ]
}
```

## 030 - Get transactions of a currency

HTTP Request: `GET /app/currencies/:currency_id/transactions`

Parameters: currency_id, page, sort, search, start_date, end_date

Request Example: `GET /app/currencies/:currency_id/transactions?page=1&sort=&search=&start_date=&end_date=`

Response Example:

```json
{
  "transactions": [
    {
      "id": "0x61e390d872b02a0991501367980c6df07d501cd328354c950ebc1992150f7198",
      "chainId": "8017",
      "createdTimestamp": 1708056329,
      "from": [
        {
          "type": "address",
          "address": "0x048adee1b0e93b30f9f7b71f18b963ca9ba5de3b"
        }
      ],
      "to": [],
      "type": "Crypto Currency",
      "status": "Success"
    }
    // ... other transactions
  ],
  "totalPages": 4,
  "transactionCount": 36
}
```

## 031 - Get balance sheet data from the evidence content

HTTP Request:`GET /app/chains/:chain_id/evidence/:evidence_id/balance_sheet`

Parameters: none

Request Example:
`GET /app/chains/8017/evidence/ea9c0c0fec25d070e0c932c359dc93862958a90d0000000000000000000000000000000000000001/balance_sheet`

Response Example:

```json
{
  "currentReport": {
    "reportID": "1",
    "reportName": "first_report",
    "reportStartTime": 1708581426,
    "reportEndTime": 1708581428,
    "reportType": "balance sheet",
    "totalAssetsFairValue": "9900.99",
    "totalLiabilitiesAndEquityFairValue": "9900.99",
    "assets": {
      "totalAmountFairValue": "9900.99",
      "details": {
        "cryptocurrency": {
          "breakdown": {
            "USDT": {
              "amount": "10001.0",
              "fairValue": "9900.99"
            },
            "ETH": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "BTC": {
              "amount": "0.0",
              "fairValue": "0.0"
            }
          }
        },
        "cashAndCashEquivalent": {
          "totalAmountFairValue": "0.0",
          "breakdown": {
            "USD": {
              "amount": "0.0",
              "fairValue": "0.0"
            }
          }
        },
        "accountsReceivable": {
          "totalAmountFairValue": "0.0",
          "breakdown": {
            "USDT": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "BTC": {
              "amount": "0.0"
            },
            "ETH": {
              "amount": "0.0",
              "fairValue": "0.0"
            }
          }
        }
      }
    },
    "liabilities": {
      "totalAmountFairValue": "9890.1",
      "details": {
        "userDeposit": {
          "totalAmountFairValue": "9890.1",
          "breakdown": {
            "USDT": {
              "amount": "9990.0",
              "fairValue": "9890.1"
            },
            "USD": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "ETH": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "BTC": {
              "amount": "0.0",
              "fairValue": "0.0"
            }
          }
        },
        "accountsPayable": {
          "totalAmountFairValue": "0.0",
          "breakdown": {
            "USDT": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "USD": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "BTC": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "ETH": {
              "amount": "0.0",
              "fairValue": "0.0"
            }
          }
        }
      }
    },
    "equity": {
      "totalAmountFairValue": "10.89",
      "details": {
        "retainedEarning": {
          "totalAmountFairValue": "10.89",
          "breakdown": {
            "USDT": {
              "amount": "11.0",
              "fairValue": "10.89"
            },
            "ETH": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "BTC": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "USD": {
              "amount": "0.0",
              "fairValue": "0.0"
            }
          }
        },
        "otherCapitalReserve": {
          "fairValue": "0.0",
          "breakdown": {
            "USD": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "USDT": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "ETH": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "BTC": {
              "amount": "0.0",
              "fairValue": "0.0"
            }
          }
        }
      }
    }
  },
  "previousReport": {
    "reportID": "1",
    "reportName": "first_report",
    "reportStartTime": 1708581426,
    "reportEndTime": 1708581428,
    "reportType": "balance sheet",
    "totalAssetsFairValue": "9900.99",
    "totalLiabilitiesAndEquityFairValue": "9900.99",
    "assets": {
      "totalAmountFairValue": "9900.99",
      "details": {
        "cryptocurrency": {
          "breakdown": {
            "USDT": {
              "amount": "10001.0",
              "fairValue": "9900.99"
            },
            "ETH": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "BTC": {
              "amount": "0.0",
              "fairValue": "0.0"
            }
          }
        },
        "cashAndCashEquivalent": {
          "totalAmountFairValue": "0.0",
          "breakdown": {
            "USD": {
              "amount": "0.0",
              "fairValue": "0.0"
            }
          }
        },
        "accountsReceivable": {
          "totalAmountFairValue": "0.0",
          "breakdown": {
            "USDT": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "BTC": {
              "amount": "0.0"
            },
            "ETH": {
              "amount": "0.0",
              "fairValue": "0.0"
            }
          }
        }
      }
    },
    "liabilities": {
      "totalAmountFairValue": "9890.1",
      "details": {
        "userDeposit": {
          "totalAmountFairValue": "9890.1",
          "breakdown": {
            "USDT": {
              "amount": "9990.0",
              "fairValue": "9890.1"
            },
            "USD": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "ETH": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "BTC": {
              "amount": "0.0",
              "fairValue": "0.0"
            }
          }
        },
        "accountsPayable": {
          "totalAmountFairValue": "0.0",
          "breakdown": {
            "USDT": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "USD": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "BTC": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "ETH": {
              "amount": "0.0",
              "fairValue": "0.0"
            }
          }
        }
      }
    },
    "equity": {
      "totalAmountFairValue": "10.89",
      "details": {
        "retainedEarning": {
          "totalAmountFairValue": "10.89",
          "breakdown": {
            "USDT": {
              "amount": "11.0",
              "fairValue": "10.89"
            },
            "ETH": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "BTC": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "USD": {
              "amount": "0.0",
              "fairValue": "0.0"
            }
          }
        },
        "otherCapitalReserve": {
          "fairValue": "0.0",
          "breakdown": {
            "USD": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "USDT": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "ETH": {
              "amount": "0.0",
              "fairValue": "0.0"
            },
            "BTC": {
              "amount": "0.0",
              "fairValue": "0.0"
            }
          }
        }
      }
    }
  }
}
```

## 032 - Get comprehensive income data from the evidence content

HTTP Request:`GET /app/chains/:chain_id/evidence/:evidence_id/comprehensive_income`

Parameters: none

Request Example:
`GET /app/chains/8017/evidence/ea9c0c0fec25d070e0c932c359dc93862958a90d0000000000000000000000000000000000000001/comprehensive_income`

Response Example:

```json
{
    "currentReport": {
        "reportType": "comprehensive income",
        "reportID": "1",
        "reportName": "first_report",
        "reportStartTime": 1708581426,
        "reportEndTime": 1708581428,
        "netProfit": "11.11",
        "income": {
            "weightedAverageCost": "0.0",
            "details": {
                "depositFee": {
                    "weightedAverageCost": "11.11",
                    "breakdown": {
                        "USDT": {
                            "amount": "11.0",
                            "weightedAverageCost": "11.11"
                        },
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "withdrawalFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "tradingFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "spreadFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "liquidationFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "guaranteedStopLossFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                }
            }
        },
        "costs": {
            "weightedAverageCost": "0.0",
            "details": {
                "technicalProviderFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "marketDataProviderFee": {
                    "weightedAverageCost": "0.0"
                },
                "newCoinListingCost": {
                    "weightedAverageCost": "0.0"
                }
            }
        },
        "operatingExpenses": {
            "weightedAverageCost": "0.0",
            "details": {
                "salaries": "0.0",
                "rent": "0.0",
                "marketing": "0.0",
                "rebateExpenses": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                }
            }
        },
        "financialCosts": {
            "weightedAverageCost": "0.0",
            "details": {
                "interestExpense": "0.0",
                "cryptocurrencyForexLosses": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "fiatToCryptocurrencyConversionLosses": "0.0",
                "cryptocurrencyToFiatConversionLosses": "0.0",
                "fiatToFiatConversionLosses": "0.0"
            }
        },
        "otherGainLosses": {
            "weightedAverageCost": "0.0",
            "details": {
                "investmentGains": "0.0",
                "forexGains": "0.0",
                "cryptocurrencyGains": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                }
            }
        }
    },
    "previousReport": {
        "reportType": "comprehensive income",
        "reportID": "1",
        "reportName": "first_report",
        "reportStartTime": 1708581426,
        "reportEndTime": 1708581428,
        "netProfit": "11.11",
        "income": {
            "weightedAverageCost": "0.0",
            "details": {
                "depositFee": {
                    "weightedAverageCost": "11.11",
                    "breakdown": {
                        "USDT": {
                            "amount": "11.0",
                            "weightedAverageCost": "11.11"
                        },
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "withdrawalFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "tradingFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "spreadFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "liquidationFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "guaranteedStopLossFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                }
            }
        },
        "costs": {
            "weightedAverageCost": "0.0",
            "details": {
                "technicalProviderFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "marketDataProviderFee": {
                    "weightedAverageCost": "0.0"
                },
                "newCoinListingCost": {
                    "weightedAverageCost": "0.0"
                }
            }
        },
        "operatingExpenses": {
            "weightedAverageCost": "0.0",
            "details": {
                "salaries": "0.0",
                "rent": "0.0",
                "marketing": "0.0",
                "rebateExpenses": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                }
            }
        },
        "financialCosts": {
            "weightedAverageCost": "0.0",
            "details": {
                "interestExpense": "0.0",
                "cryptocurrencyForexLosses": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "fiatToCryptocurrencyConversionLosses": "0.0",
                "cryptocurrencyToFiatConversionLosses": "0.0",
                "fiatToFiatConversionLosses": "0.0"
            }
        },
        "otherGainLosses": {
            "weightedAverageCost": "0.0",
            "details": {
                "investmentGains": "0.0",
                "forexGains": "0.0",
                "cryptocurrencyGains": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                }
            }
        }
    },
    "lastYearReport": {
        "reportType": "comprehensive income",
        "reportID": "1",
        "reportName": "first_report",
        "reportStartTime": 1708581426,
        "reportEndTime": 1708581428,
        "netProfit": "11.11",
        "income": {
            "weightedAverageCost": "0.0",
            "details": {
                "depositFee": {
                    "weightedAverageCost": "11.11",
                    "breakdown": {
                        "USDT": {
                            "amount": "11.0",
                            "weightedAverageCost": "11.11"
                        },
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "withdrawalFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "tradingFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "spreadFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "liquidationFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "guaranteedStopLossFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                }
            }
        },
        "costs": {
            "weightedAverageCost": "0.0",
            "details": {
                "technicalProviderFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "marketDataProviderFee": {
                    "weightedAverageCost": "0.0"
                },
                "newCoinListingCost": {
                    "weightedAverageCost": "0.0"
                }
            }
        },
        "operatingExpenses": {
            "weightedAverageCost": "0.0",
            "details": {
                "salaries": "0.0",
                "rent": "0.0",
                "marketing": "0.0",
                "rebateExpenses": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                }
            }
        },
        "financialCosts": {
            "weightedAverageCost": "0.0",
            "details": {
                "interestExpense": "0.0",
                "cryptocurrencyForexLosses": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "fiatToCryptocurrencyConversionLosses": "0.0",
                "cryptocurrencyToFiatConversionLosses": "0.0",
                "fiatToFiatConversionLosses": "0.0"
            }
        },
        "otherGainLosses": {
            "weightedAverageCost": "0.0",
            "details": {
                "investmentGains": "0.0",
                "forexGains": "0.0",
                "cryptocurrencyGains": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                }
            }
        }
    }
}
```

## 033 - Get statements of cash flow data from evidence content

HTTP Request:`GET /app/chains/:chain_id/evidence/:evidence_id/cash_flow`

Parameters: none

Request Example:
`GET /app/chains/8017/evidence/ea9c0c0fec25d070e0c932c359dc93862958a90d0000000000000000000000000000000000000001/cash_flow`

Response Example:

```json
{
    "currentReport": {
        "reportType": "cash flow sheet",
        "reportID": "1",
        "reportName": "first_report",
        "reportStartTime": 1708581426,
        "reportEndTime": 1708581428,
        "supplementalScheduleOfNonCashOperatingActivities": {
            "weightedAverageCost": "10101.01",
            "details": {
                "cryptocurrenciesPaidToCustomersForPerpetualContractProfits": {
                    "weightedAverageCost": "0.0"
                },
                "cryptocurrenciesDepositedByCustomers": {
                    "weightedAverageCost": "10089.9",
                    "breakdown": {
                        "USDT": {
                            "amount": "9990.0",
                            "weightedAverageCost": "10089.9"
                        },
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cryptocurrenciesWithdrawnByCustomers": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cryptocurrenciesPaidToSuppliersForExpenses": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cryptocurrencyInflows": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cryptocurrencyOutflows": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "purchaseOfCryptocurrenciesWithNonCashConsideration": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "disposalOfCryptocurrenciesForNonCashConsideration": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cryptocurrenciesReceivedFromCustomersAsTransactionFees": {
                    "weightedAverageCost": "11.11",
                    "breakdown": {
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                }
            }
        },
        "otherSupplementaryItems": {
            "details": {
                "relatedToNonCash": {
                    "cryptocurrenciesEndOfPeriod": {
                        "weightedAverageCost": "10101.01"
                    },
                    "cryptocurrenciesBeginningOfPeriod": {
                        "weightedAverageCost": "0.0"
                    }
                },
                "relatedToCash": {
                    "netIncreaseDecreaseInCashCashEquivalentsAndRestrictedCash": {
                        "weightedAverageCost": "0.0"
                    },
                    "cryptocurrenciesBeginningOfPeriod": {
                        "weightedAverageCost": "0.0"
                    },
                    "cryptocurrenciesEndOfPeriod": {
                        "weightedAverageCost": "0.0"
                    }
                }
            }
        },
        "operatingActivities": {
            "weightedAverageCost": "0.0",
            "details": {
                "cashDepositedByCustomers": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cashWithdrawnByCustomers": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "purchaseOfCryptocurrencies": {
                    "weightedAverageCost": "0.0"
                },
                "disposalOfCryptocurrencies": {
                    "weightedAverageCost": "0.0"
                },
                "cashReceivedFromCustomersAsTransactionFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cashPaidToSuppliersForExpenses": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                }
            }
        },
        "investingActivities": {
            "weightedAverageCost": "0.0"
        },
        "financingActivities": {
            "weightedAverageCost": "0.0",
            "details": {
                "proceedsFromIssuanceOfCommonStock": {
                    "weightedAverageCost": "0.0"
                },
                "longTermDebt": {
                    "weightedAverageCost": "0.0"
                },
                "shortTermBorrowings": {
                    "weightedAverageCost": "0.0"
                },
                "paymentsOfDividends": {
                    "weightedAverageCost": "0.0"
                },
                "treasuryStock": {
                    "weightedAverageCost": "0.0"
                }
            }
        }
    },
    "previousReport": {
        "reportType": "cash flow sheet",
        "reportID": "1",
        "reportName": "first_report",
        "reportStartTime": 1708581426,
        "reportEndTime": 1708581428,
        "supplementalScheduleOfNonCashOperatingActivities": {
            "weightedAverageCost": "10101.01",
            "details": {
                "cryptocurrenciesPaidToCustomersForPerpetualContractProfits": {
                    "weightedAverageCost": "0.0"
                },
                "cryptocurrenciesDepositedByCustomers": {
                    "weightedAverageCost": "10089.9",
                    "breakdown": {
                        "USDT": {
                            "amount": "9990.0",
                            "weightedAverageCost": "10089.9"
                        },
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cryptocurrenciesWithdrawnByCustomers": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cryptocurrenciesPaidToSuppliersForExpenses": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cryptocurrencyInflows": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cryptocurrencyOutflows": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "purchaseOfCryptocurrenciesWithNonCashConsideration": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "disposalOfCryptocurrenciesForNonCashConsideration": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cryptocurrenciesReceivedFromCustomersAsTransactionFees": {
                    "weightedAverageCost": "11.11",
                    "breakdown": {
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                }
            }
        },
        "otherSupplementaryItems": {
            "details": {
                "relatedToNonCash": {
                    "cryptocurrenciesEndOfPeriod": {
                        "weightedAverageCost": "10101.01"
                    },
                    "cryptocurrenciesBeginningOfPeriod": {
                        "weightedAverageCost": "0.0"
                    }
                },
                "relatedToCash": {
                    "netIncreaseDecreaseInCashCashEquivalentsAndRestrictedCash": {
                        "weightedAverageCost": "0.0"
                    },
                    "cryptocurrenciesBeginningOfPeriod": {
                        "weightedAverageCost": "0.0"
                    },
                    "cryptocurrenciesEndOfPeriod": {
                        "weightedAverageCost": "0.0"
                    }
                }
            }
        },
        "operatingActivities": {
            "weightedAverageCost": "0.0",
            "details": {
                "cashDepositedByCustomers": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cashWithdrawnByCustomers": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "purchaseOfCryptocurrencies": {
                    "weightedAverageCost": "0.0"
                },
                "disposalOfCryptocurrencies": {
                    "weightedAverageCost": "0.0"
                },
                "cashReceivedFromCustomersAsTransactionFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cashPaidToSuppliersForExpenses": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                }
            }
        },
        "investingActivities": {
            "weightedAverageCost": "0.0"
        },
        "financingActivities": {
            "weightedAverageCost": "0.0",
            "details": {
                "proceedsFromIssuanceOfCommonStock": {
                    "weightedAverageCost": "0.0"
                },
                "longTermDebt": {
                    "weightedAverageCost": "0.0"
                },
                "shortTermBorrowings": {
                    "weightedAverageCost": "0.0"
                },
                "paymentsOfDividends": {
                    "weightedAverageCost": "0.0"
                },
                "treasuryStock": {
                    "weightedAverageCost": "0.0"
                }
            }
        }
    },
    "lastYearReport": {
        "reportType": "cash flow sheet",
        "reportID": "1",
        "reportName": "first_report",
        "reportStartTime": 1708581426,
        "reportEndTime": 1708581428,
        "supplementalScheduleOfNonCashOperatingActivities": {
            "weightedAverageCost": "10101.01",
            "details": {
                "cryptocurrenciesPaidToCustomersForPerpetualContractProfits": {
                    "weightedAverageCost": "0.0"
                },
                "cryptocurrenciesDepositedByCustomers": {
                    "weightedAverageCost": "10089.9",
                    "breakdown": {
                        "USDT": {
                            "amount": "9990.0",
                            "weightedAverageCost": "10089.9"
                        },
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cryptocurrenciesWithdrawnByCustomers": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cryptocurrenciesPaidToSuppliersForExpenses": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cryptocurrencyInflows": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cryptocurrencyOutflows": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "purchaseOfCryptocurrenciesWithNonCashConsideration": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "disposalOfCryptocurrenciesForNonCashConsideration": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cryptocurrenciesReceivedFromCustomersAsTransactionFees": {
                    "weightedAverageCost": "11.11",
                    "breakdown": {
                        "USDT": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "ETH": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        },
                        "BTC": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                }
            }
        },
        "otherSupplementaryItems": {
            "details": {
                "relatedToNonCash": {
                    "cryptocurrenciesEndOfPeriod": {
                        "weightedAverageCost": "10101.01"
                    },
                    "cryptocurrenciesBeginningOfPeriod": {
                        "weightedAverageCost": "0.0"
                    }
                },
                "relatedToCash": {
                    "netIncreaseDecreaseInCashCashEquivalentsAndRestrictedCash": {
                        "weightedAverageCost": "0.0"
                    },
                    "cryptocurrenciesBeginningOfPeriod": {
                        "weightedAverageCost": "0.0"
                    },
                    "cryptocurrenciesEndOfPeriod": {
                        "weightedAverageCost": "0.0"
                    }
                }
            }
        },
        "operatingActivities": {
            "weightedAverageCost": "0.0",
            "details": {
                "cashDepositedByCustomers": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cashWithdrawnByCustomers": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "purchaseOfCryptocurrencies": {
                    "weightedAverageCost": "0.0"
                },
                "disposalOfCryptocurrencies": {
                    "weightedAverageCost": "0.0"
                },
                "cashReceivedFromCustomersAsTransactionFee": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                },
                "cashPaidToSuppliersForExpenses": {
                    "weightedAverageCost": "0.0",
                    "breakdown": {
                        "USD": {
                            "amount": "0.0",
                            "weightedAverageCost": "0.0"
                        }
                    }
                }
            }
        },
        "investingActivities": {
            "weightedAverageCost": "0.0"
        },
        "financingActivities": {
            "weightedAverageCost": "0.0",
            "details": {
                "proceedsFromIssuanceOfCommonStock": {
                    "weightedAverageCost": "0.0"
                },
                "longTermDebt": {
                    "weightedAverageCost": "0.0"
                },
                "shortTermBorrowings": {
                    "weightedAverageCost": "0.0"
                },
                "paymentsOfDividends": {
                    "weightedAverageCost": "0.0"
                },
                "treasuryStock": {
                    "weightedAverageCost": "0.0"
                }
            }
        }
    }
}
```
