# getReports
- 提供用來生成 TideBit-DeFi 的財報的資料，財報包含：損益表、資產負債表、現金流量表、風險分析。
- 可以指定某一日的資料，會回傳兩份報表，一份是指定日期的報表(dailyReport)，另一份是指定日期往回推30日至指定日期的報表(monthlyReport)。
- 如果沒有指定日期則回傳最新的報表，以8/8呼叫 api 為例，若沒有指定日期則回回傳 8/7(dailyReport) 及 7/8～8/7(monthlyReport) 的兩份報表。
## Request
### Request url
```typescript
GET /reports/daily
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| date | string  | 可以指定某一日的資料，ex: '2023-08-07' | false | null |


### Request Example
list User Histories
```typescript
GET /reports/daily?date='2023-08-07'
```
## Response
### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | { dailyReport: ReportDto; monthlyReport: ReportDto; } | |

#### ReportDto
```=typescript
export class ReportDto {
  id: string;
  date: string;
  begin: number;
  end: number;
  balanceSheet: {
    vaultAmounts: AmountWithRateDto;
    ourHoldAmounts: AmountWithRateDto;
    userHoldAmounts: AmountWithRateDto;
    userMargins: AmountWithRateDto;
    accountsReceivable: number;
    accountsPayable: number;
  };
  cashFlow: {
    profits: {
      totalProfit: number;
      spreadFees: AmountWithRateDto;
      stopFees: AmountWithRateDto;
      closeFees: AmountWithRateDto;
    };
    buyCryptos: AmountWithRateDto;
    sellCryptos: AmountWithRateDto;
    deposits: AmountWithRateDto;
    withdraws: AmountWithRateDto;
  };
  comprehensiveIncome: {
    gasFee: AmountWithRateDto;
    feeToOtherExchanges: AmountWithRateDto;
    interest: AmountWithRateDto;
  };
  suspiciousAccounts: SuspiciousAccountDto;
  vaultAddresses: VaultAddressDto;
  exchangeRate: ExchangeRateDto;
  exchangeRates: {
    [dateInSecond: string]: ExchangeRateDto;
  };
  createdAt: number;
  updatedAt: number;
}
export class AmountWithRateDto {
  totalAmount: number;
  inCurrencies: {
    [currency: string]: {
      amount: number;
      amountInUSD: number;
      costRate?: number; // Info: 成本匯率 （20230728 - tzuhan）
      cost?: number; // Info: 成本價 （20230728 - tzuhan）
      currentRate: number; // Info: 出財報當下的匯率 （20230728 - tzuhan）
      value?: number; // Info: 交易價值(amount * 每筆交易發生當下的匯率) （20230728 - tzuhan）
    };
  };
}

export class VaultAddressDto {
  [contract: string]: {
    contract: string;
    begin: number;
    end?: number;
  };
}
export type SuspiciousOwnBehavior =
  | 'Large_Withdrawals'
  | 'Large_Deposits'
  | 'Multiple_Withdrawals'
  | 'Multiple_Deposits';

export type SuspiciousThirdPartyRalationBehavior =
  | 'Multiple_Transfers'
  | 'Frequently_Large_Transfers'
  | 'High-Risk_IP'
  | 'Connections_with_Coin_Mixers'
  | 'Involvement_with_the_Dark Web'
  | 'Transactions_with_Blacklisted_Entities'
  | 'Involvement_with_Gambling_Websites';

export class SuspiciousAccountDto {
  [address: string]: {
    address: string;
    ownBehavior: SuspiciousOwnBehavior[];
    thirdPartyRalationBehavior: SuspiciousThirdPartyRalationBehavior[];
  };
}
```

### Response Example
- 成功的回傳
```json
{
    "success": true,
    "code": "00000000",
    "reason": "ERROR_MESSAGE.SUCCESS",
    "data": {
        "dailyReport": {
            "id": "daily_report_1691366400_1691452799",
            "date": "2023-08-07T23:59:59.000Z",
            "begin": 1691366400,
            "end": 1691452799,
            "balanceSheet": {
                "vaultAmounts": {
                    "totalAmount": 0,
                    "inCurrencies": {
                        "ETH": {
                            "amount": 0,
                            "amountInUSD": 0,
                            "currentRate": 1829.4
                        },
                        "BTC": {
                            "amount": 0,
                            "amountInUSD": 0,
                            "currentRate": 29179.3
                        },
                        "USDT": {
                            "amount": 0,
                            "amountInUSD": 0,
                            "currentRate": 1
                        }
                    }
                },
                "ourHoldAmounts": {
                    "totalAmount": 0,
                    "inCurrencies": {
                        "ETH": {
                            "amount": 0,
                            "amountInUSD": 0,
                            "costRate": 1,
                            "currentRate": 1829.4
                        },
                        "BTC": {
                            "amount": 0,
                            "amountInUSD": 0,
                            "costRate": 1,
                            "currentRate": 29179.3
                        },
                        "USDT": {
                            "amount": 0,
                            "amountInUSD": 0,
                            "costRate": 1,
                            "currentRate": 1
                        }
                    }
                },
                "userHoldAmounts": {
                    "totalAmount": 26170.972830216004,
                    "inCurrencies": {
                        "BTC": {
                            "amount": 0,
                            "amountInUSD": 0,
                            "currentRate": 29179.3
                        },
                        "ETH": {
                            "amount": 0,
                            "amountInUSD": 0,
                            "currentRate": 1829.4
                        },
                        "USDT": {
                            "amount": 26170.972830216004,
                            "amountInUSD": 26170.972830216004,
                            "currentRate": 1
                        }
                    }
                },
                "userMargins": {
                    "totalAmount": 0,
                    "inCurrencies": {}
                },
                "accountsReceivable": 0,
                "accountsPayable": 0
            },
            "cashFlow": {
                "profits": {
                    "totalProfit": -0.07869,
                    "spreadFees": {
                        "totalAmount": -0.07869,
                        "inCurrencies": {
                            "USDT": {
                                "amount": -0.07869,
                                "amountInUSD": -0.07869,
                                "value": -0.07869,
                                "currentRate": 1
                            }
                        }
                    },
                    "stopFees": {
                        "totalAmount": 0,
                        "inCurrencies": {}
                    },
                    "closeFees": {
                        "totalAmount": 0,
                        "inCurrencies": {
                            "USDT": {
                                "amount": 0,
                                "amountInUSD": 0,
                                "value": 0,
                                "currentRate": 1
                            }
                        }
                    }
                },
                "buyCryptos": {
                    "totalAmount": 0,
                    "inCurrencies": {}
                },
                "sellCryptos": {
                    "totalAmount": 0,
                    "inCurrencies": {}
                },
                "deposits": {
                    "totalAmount": 500,
                    "inCurrencies": {
                        "USDT": {
                            "amount": 500,
                            "amountInUSD": 500,
                            "currentRate": 1
                        }
                    }
                },
                "withdraws": {
                    "totalAmount": 0,
                    "inCurrencies": {}
                }
            },
            "comprehensiveIncome": {
                "gasFee": {
                    "totalAmount": 0,
                    "inCurrencies": {}
                },
                "feeToOtherExchanges": {
                    "totalAmount": 0,
                    "inCurrencies": {}
                },
                "interest": {
                    "totalAmount": 0,
                    "inCurrencies": {}
                }
            },
            "suspiciousAccounts": {},
            "vaultAddresses": {},
            "exchangeRate": {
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
                }
            },
            "exchangeRates": {},
            "createdAt": 1691463709,
            "updatedAt": 1691463709
        },
        "monthlyReport": {
            "id": "monthly_report_1688774400_1691452799",
            "date": "2023-08-07T23:59:59.000Z",
            "begin": 1688774400,
            "end": 1691452799,
            "balanceSheet": {
                "vaultAmounts": {
                    "totalAmount": 0,
                    "inCurrencies": {
                        "ETH": {
                            "amount": 0,
                            "amountInUSD": 0,
                            "currentRate": 1829.4
                        },
                        "BTC": {
                            "amount": 0,
                            "amountInUSD": 0,
                            "currentRate": 29179.3
                        },
                        "USDT": {
                            "amount": 0,
                            "amountInUSD": 0,
                            "currentRate": 1
                        }
                    }
                },
                "ourHoldAmounts": {
                    "totalAmount": 0,
                    "inCurrencies": {
                        "ETH": {
                            "amount": 0,
                            "amountInUSD": 0,
                            "costRate": 1,
                            "currentRate": 1829.4
                        },
                        "BTC": {
                            "amount": 0,
                            "amountInUSD": 0,
                            "costRate": 1,
                            "currentRate": 29179.3
                        },
                        "USDT": {
                            "amount": 0,
                            "amountInUSD": 0,
                            "costRate": 1,
                            "currentRate": 1
                        }
                    }
                },
                "userHoldAmounts": {
                    "totalAmount": 26170.972830216004,
                    "inCurrencies": {
                        "ETH": {
                            "amount": 0,
                            "amountInUSD": 0,
                            "currentRate": 1829.4
                        },
                        "BTC": {
                            "amount": 0,
                            "amountInUSD": 0,
                            "currentRate": 29179.3
                        },
                        "USDT": {
                            "amount": 26170.972830216004,
                            "amountInUSD": 26170.972830216004,
                            "currentRate": 1
                        }
                    }
                },
                "userMargins": {
                    "totalAmount": 0,
                    "inCurrencies": {}
                },
                "accountsReceivable": 0,
                "accountsPayable": 0
            },
            "cashFlow": {
                "profits": {
                    "totalProfit": 36.291211199596006,
                    "spreadFees": {
                        "totalAmount": -6.383168800403997,
                        "inCurrencies": {
                            "USDT": {
                                "amount": -6.383168800403997,
                                "amountInUSD": -6.383168800403997,
                                "value": -6.383168800403997,
                                "currentRate": 1
                            }
                        }
                    },
                    "stopFees": {
                        "totalAmount": 42.67438,
                        "inCurrencies": {
                            "USDT": {
                                "amount": 42.67438,
                                "amountInUSD": 42.67438,
                                "value": 42.67438,
                                "currentRate": 1
                            }
                        }
                    },
                    "closeFees": {
                        "totalAmount": 0,
                        "inCurrencies": {
                            "USDT": {
                                "amount": 0,
                                "amountInUSD": 0,
                                "value": 0,
                                "currentRate": 1
                            }
                        }
                    }
                },
                "buyCryptos": {
                    "totalAmount": 0,
                    "inCurrencies": {}
                },
                "sellCryptos": {
                    "totalAmount": 0,
                    "inCurrencies": {}
                },
                "deposits": {
                    "totalAmount": 9700,
                    "inCurrencies": {
                        "USDT": {
                            "amount": 9700,
                            "amountInUSD": 9700,
                            "currentRate": 1
                        }
                    }
                },
                "withdraws": {
                    "totalAmount": 0,
                    "inCurrencies": {}
                }
            },
            "comprehensiveIncome": {
                "gasFee": {
                    "totalAmount": 0,
                    "inCurrencies": {}
                },
                "feeToOtherExchanges": {
                    "totalAmount": 0,
                    "inCurrencies": {}
                },
                "interest": {
                    "totalAmount": 0,
                    "inCurrencies": {}
                }
            },
            "suspiciousAccounts": {},
            "vaultAddresses": {},
            "exchangeRate": {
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
                }
            },
            "exchangeRates": {},
            "createdAt": 1691463709,
            "updatedAt": 1691463709
        }
    }
}
```
- 失敗的回傳
```json
{
    "success": false,
    "code":  "01000000",
    "reason": "internal server error",
    "data": null
}
```
