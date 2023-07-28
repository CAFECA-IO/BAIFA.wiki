# getDailyReport
- 提供用來生成 TideBit-DeFi 的財報的資料，財報包含：損益表、資產負債表、現金流量表、風險分析。
## Request
### Request url
```typescript
GET /reports/daily
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| date | string  | 可以指定某一日的資料，ex: '2023-07-18' | false | null |


### Request Example
list User Histories
```typescript
GET /reports/daily?date='2023-07-18'
```
## Response
### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | ReportDto | |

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
    "code": "ERROR_MESSAGE.SUCCESS",
    "data": {
        "id": "daily_report_1690416000_1690502399",
        "date": "2023-07-27T00:00:00.000Z",
        "begin": 1687824000,
        "end": 1690502399,
        "balanceSheet": {
            "vaultAmounts": {
                "totalAmount": 0,
                "inCurrencies": {
                    "ETH": {
                        "amount": 0,
                        "amountInUSD": 0,
                        "currentRate": 0
                    },
                    "BTC": {
                        "amount": 0,
                        "amountInUSD": 0,
                        "currentRate": 0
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
                        "currentRate": 0
                    },
                    "BTC": {
                        "amount": 0,
                        "amountInUSD": 0,
                        "costRate": 1,
                        "currentRate": 0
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
                "totalAmount": 7903.7494792442,
                "inCurrencies": {
                    "BTC": {
                        "amount": 0,
                        "amountInUSD": 0,
                        "currentRate": 0
                    },
                    "USDT": {
                        "amount": 7903.7494792442,
                        "amountInUSD": 7903.7494792442,
                        "currentRate": 1
                    },
                    "ETH": {
                        "amount": 0,
                        "amountInUSD": 0,
                        "currentRate": 0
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
                "totalProfit": 0.00000203576216000023,
                "spreadFees": {
                    "totalAmount": 0.00000203576216000023,
                    "inCurrencies": {
                        "USDT": {
                            "amount": 0.00000203576216000023,
                            "amountInUSD": 0.00000203576216000023,
                            "value": 0.00000203576216000023,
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
                "totalAmount": 6800,
                "inCurrencies": {
                    "USDT": {
                        "amount": 6800,
                        "amountInUSD": 6800,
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
                "buyPrice": 0,
                "sellPrice": 0,
                "inUSD": 0,
                "timestamp": 1690554168
            },
            "BTC": {
                "currency": "BTC",
                "buyPrice": 0,
                "sellPrice": 0,
                "inUSD": 0,
                "timestamp": 1690554168
            },
            "USDT": {
                "currency": "USDT",
                "buyPrice": 1,
                "sellPrice": 1,
                "inUSD": 1,
                "timestamp": 1690554168
            }
        },
        "exchangeRates": {},
        "createdAt": 1690554170,
        "updatedAt": 1690554170
    },
    "code": "00000000",
    "reason": "ERROR_MESSAGE.SUCCESS"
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
