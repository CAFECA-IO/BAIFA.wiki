# getDailyReport
- 提供用來生成 TideBit-DeFi 的財報的資料，財報包含：損益表、資產負債表、現金流量表、風險分析。
## Request
### Request url
```typescript
GET /api/baifa/report
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| date | string  | 可以指定某一日的資料，ex: '2023-07-18' | false | null |


### Request Example
list User Histories
```typescript
GET /api/baifa/report?date='2023-07-18'
```
## Response
### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | BaifaDto | |

#### BaifaDto
```
export class BaifaDto {
  id: string;
  date: string;
  begin: number;
  end: number;
  userHoldAmounts: {
    totalUserHoldAmount: number;
    userHoldAmounts: {
      currency: string;
      amount: number;
      rate: number;
      amountInUSDT: number;
    }[];
  };
  deposits: {
    totalDepositsAmount: number;
    deposits: {
      currency: string;
      deposit: number;
      rate: number;
      depositInUSDT: number;
    }[];
  };
  withdraws: {
    totalWithdrawsAmount: number;
    withdraws: {
      currency: string;
      withdraw: number;
      rate: number;
      withdrawInUSDT: number;
    }[];
  };
  spreadFees: {
    totalSpreadFee: number;
    spreadFees: {
      unitAsset: string;
      spreadFee: number;
      rate: number;
      spreadFeeInUSDT: number;
    }[];
  };
  stopFees: {
    totalStopFee: number;
    stopFees: {
      unitAsset: string;
      stopFee: number;
      rate: number;
      stopFeeInUSDT: number;
    }[];
  };
  closeFees: {
    totalCloseFee: number;
    closeFees: {
      unitAsset: string;
      closeFee: number;
      rate: number;
      closeFeeInUSDT: number;
    }[];
  };
  buyCryptosByFiat: {
    totalBuyCryptoByFiat: number;
    buyCryptosByFiat: {
      currency: string;
      rate: number;
      amount: number;
      amountInUSDT: number;
    }[];
  };
  buyCryptosByCrypto: {
    totalBuyCryptoByCrypto: number;
    buyCryptosByCrypto: {
      currency: string;
      rate: number;
      amount: number;
      amountInUSDT: number;
    }[];
  };
  sellCryptos: {
    totalSellCrypto: number;
    sellCryptos: {
      currency: string;
      rate: number;
      amount: number;
      amountInUSDT: number;
    }[];
  };
  suspiciousTransactions: {
    userAddress: string;
    transactionAddress: string;
    txhash: string;
    txhashLink: string;
    type: string;
    time: string;
    status: string;
    reason: string;
  }[];
  marginsInOtherSystem: {
    totalMarginInOtherSystem: number;
    marginsInOtherSystem: {
      marginAsset: string;
      marginAmount: number;
      rate: number;
      marginAmountInUSDT: number;
    }[];
  };
  marginsInOurSystem: {
    totalMarginInOurSystem: number;
    marginsInOurSystem: {
      marginAsset: string;
      marginAmount: number;
      rate: number;
      marginAmountInUSDT: number;
    }[];
  };
  cfdTradeAmounts: {
    totalCFDTradeAmount: number;
    cfdTradeAmounts: {
      targetAsset: string;
      tradeAmount: number;
      rate: number;
      tradeAmountInUSDT: number;
    }[];
  };
  createdAt: number;
}
```

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "list Histories",
    "payload": {
        "id": "daily_report_1689609600_1689695999",
        "date": "Tue Jul 18 2023 00:00:00 GMT+0800 (China Standard Time)",
        "begin": 1689609600,
        "end": 1689695999,
        "userHoldAmounts": {
            "totalUserHoldAmount": 21420.342830216006,
            "userHoldAmounts": [
                {
                    "currency": "ETH",
                    "amount": 0,
                    "rate": 1907.08,
                    "amountInUSDT": 0
                },
                {
                    "currency": "USDT",
                    "amount": 21420.342830216006,
                    "rate": 1,
                    "amountInUSDT": 21420.342830216006
                },
                {
                    "currency": "BTC",
                    "amount": 0,
                    "rate": 30153.6,
                    "amountInUSDT": 0
                }
            ]
        },
        "deposits": {
            "totalDepositsAmount": 500,
            "deposits": [
                {
                    "currency": "USDT",
                    "deposit": 500,
                    "rate": 1,
                    "depositInUSDT": 500
                }
            ]
        },
        "withdraws": {
            "totalWithdrawsAmount": 0,
            "withdraws": []
        },
        "spreadFees": {
            "totalSpreadFee": -0.02568,
            "spreadFees": [
                {
                    "unitAsset": "USDT",
                    "spreadFee": -0.02568,
                    "rate": 1,
                    "spreadFeeInUSDT": -0.02568
                }
            ]
        },
        "stopFees": {
            "totalStopFee": 0,
            "stopFees": []
        },
        "closeFees": {
            "totalCloseFee": 0,
            "closeFees": [
                {
                    "unitAsset": "USDT",
                    "closeFee": 0,
                    "rate": 1,
                    "closeFeeInUSDT": 0
                }
            ]
        },
        "buyCryptosByFiat": {
            "totalBuyCryptoByFiat": 0,
            "buyCryptosByFiat": []
        },
        "buyCryptosByCrypto": {
            "totalBuyCryptoByCrypto": 0,
            "buyCryptosByCrypto": [
                {
                    "currency": "BTC",
                    "rate": 30153.6,
                    "amount": 0,
                    "amountInUSDT": 0
                }
            ]
        },
        "sellCryptos": {
            "totalSellCrypto": 0,
            "sellCryptos": []
        },
        "suspiciousTransactions": [],
        "createdAt": 1689834879
    },
}
```
- 失敗的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": false,
    "code":  "01000000",
    "message": "internal server error",
    "payload": null
}
```
