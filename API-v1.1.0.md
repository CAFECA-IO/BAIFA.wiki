DOMAIN: https://baifa.io  
BASE URI: /api/v1

## Accounting Report

### `/balance_sheet`

### `/cash-flow`

### `/comprehensive-income`

## Blockchain Explorer

### `/app`

### 001 Homepage

HTTP Request: `GET /app`

Response Example:

```json
{
  "chains": 5,
  "cryptoCurrencies": 5,
  "blackList": 7
}
```

### 002 Get data of chains

HTTP Request: `GET /app/chains`

Response Example:

```json
[
  {
    "chainId": "eth",
    "chainName": "Ethereum",
    "chainIcon": "/currencies/eth.svg",
    "blocks": 56789,
    "transactions": 123456
  },
  {
    "chainId": "bit",
    "chainName": "Bitcoin",
    "chainIcon": "/currencies/bit.svg",
    "blocks": 67890,
    "transactions": 987654
  },
  {
    "chainId": "isun",
    "chainName": "iSunCloud",
    "chainIcon": "/currencies/isun.svg",
    "blocks": 17313,
    "transactions": 917361
  },
  {
    "chainId": "usdt",
    "chainName": "Tether",
    "chainIcon": "/currencies/usdt.svg",
    "blocks": 34567,
    "transactions": 567890
  },
  {
    "chainId": "bnb",
    "chainName": "Binance",
    "chainIcon": "/currencies/bnb.svg",
    "blocks": 45678,
    "transactions": 789012
  }
  // ... other chains
]
```

### 003 Get data of a chain

HTTP Request: `GET /app/chains/:chainId`

Response Example:

```json
{
  "chainId": "isun",
  "chainName": "iSunCloud",
  "chainIcon": "/currencies/isun.svg",
  "blockData": [
    {
      "id": "230020",
      "chainId": "isun",
      "createdTimestamp": 1673940795,
      "stability": "MEDIUM"
    },
    {
      "id": "230021",
      "chainId": "isun",
      "createdTimestamp": 1679978900,
      "stability": "HIGH"
    },
    {
      "id": "230022",
      "chainId": "isun",
      "createdTimestamp": 1680176231,
      "stability": "LOW"
    }
    //...
  ],
  "transactionData": [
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
    //...
  ]
}
```

### 003-1 Select Period for blocks

HTTP Request: `GET /app/chains/:chainId?/blocks/start_date=${startTimestamp}&end_date=${endTimestamp}`

Parameters: `start_date`、`end_date` 根據時間區段回傳資料

Request Example:
`GET /app/chains/isun?start_date=1680176231&end_date=1679978900`

Response Example:

```json
{
  "chainId": "isun",
  "chainName": "iSunCloud",
  "chainIcon": "/currencies/isun.svg",
  "blockData": [
    {
      "id": "230020",
      "chainId": "isun",
      "createdTimestamp": 1673940795,
      "stability": "MEDIUM"
    },
    {
      "id": "230021",
      "chainId": "isun",
      "createdTimestamp": 1679978900,
      "stability": "HIGH"
    },
    {
      "id": "230022",
      "chainId": "isun",
      "createdTimestamp": 1680176231,
      "stability": "LOW"
    }
    //...
  ],
  "transactionData": [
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
    //...
  ]
}
```

### 003-2 Select Period for transactions

HTTP Request: `GET /app/chains/:chainId?/transactions/start_date=${startTimestamp}&end_date=${endTimestamp}`

Parameters: `start_date`、`end_date` 根據時間區段回傳資料

Request Example:
`GET /app/chains/isun?start_date=1680176231&end_date=1679978900`

Response Example:

```json
{
  "chainId": "isun",
  "chainName": "iSunCloud",
  "chainIcon": "/currencies/isun.svg",
  "blockData": [
    {
      "id": "230020",
      "chainId": "isun",
      "createdTimestamp": 1673940795,
      "stability": "MEDIUM"
    },
    {
      "id": "230021",
      "chainId": "isun",
      "createdTimestamp": 1679978900,
      "stability": "HIGH"
    },
    {
      "id": "230022",
      "chainId": "isun",
      "createdTimestamp": 1680176231,
      "stability": "LOW"
    }
    //...
  ],
  "transactionData": [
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
    //...
  ]
}
```

### 004

HTTP Request: `GET /app/chains/:chainId/block/:blockId`

Response Example:

```json
{
  "id": "230021",
  "chainId": "isun",
  "chainIcon": "/currencies/isun.svg",
  "stability": "HIGH", //"MEDIUM" | "HIGH" | "LOW"
  "createdTimestamp": 1679978900,
  "managementTeam": ["Alice", "Bob", "Charlie"],
  "transactionCount": 25,
  "miner": "0x1234567890",
  "reward": 2.5,
  "size": 3523, //bytes
  "previousBlockId": "230020",
  "nextBlockId": "230022"
}
```

### 005

HTTP Request: `GET /app/chains/:chainId/transactions/:transactionId`

Response Example:

```json
{
  "id": "930071",
  "hash": "0xE47Dcf8aF9829AD3c4E31409eB6ECfecd046d1BD",
  "type": "NFT",
  "status": "PROCESSING",
  "chainId": "isun",
  "chainIcon": "/currencies/isun.svg",
  "blockId": "230021",
  "createdTimestamp": 1688342795,
  "fromAddressId": "130008",
  "toAddressId": "310029",
  "evidenceId": "530029",
  "value": 0.01,
  "fee": 0.01,
  "flaggingType": "RED_FLAG_DETAIL_PAGE.FLAG_TYPE_MULTIPLE_RECEIVES"
}
```

### 006

HTTP Request: `GET /app/chains/:chainId/address/:addressId`

Response Example:

```json
{
  "id": "110132",
  "type": "address",
  "addressHash": "0x2775D3190693fEc256d156f9f74Cd8843A79",
  "chainId": "btc",
  "chainIcon": "/currencies/isun.svg",
  "createdTimestamp": 1680827461,
  "latestActiveTime": 1682935384,
  "relatedAddressIds": ["110029", "112840", "114007"],
  "interactedAddressCount": 3,
  "interactedContactCount": 2,
  "reviewData": [
    {
      "id": "T93015400001",
      "transactionId": "930154",
      "chainId": "btc",
      "createdTimestamp": 1689352795,
      "authorAddressId": "324801",
      "content": "This is a review",
      "stars": 3
    },
    {
      "id": "T93015400002",
      "transactionId": "930154",
      "chainId": "btc",
      "createdTimestamp": 1689752690,
      "authorAddressId": "327923",
      "content": "This is a review",
      "stars": 3
    }
    //...
  ],
  "transactionHistoryData": [
    {
      "id": "930154",
      "createdTimestamp": 1679978987,
      "type": "Crypto Currency",
      "status": "SUCCESS"
    },
    {
      "id": "930785",
      "createdTimestamp": 1687909392,
      "type": "Evidence",
      "status": "FAILED"
    }
    //...
  ],
  "blockProducedData": [
    {
      "id": "230976",
      "createdTimestamp": 1678940724,
      "stability": "MEDIUM"
    },
    {
      "id": "234680",
      "createdTimestamp": 1684176283,
      "stability": "LOW"
    }
    //...
  ],
  "flaggingCount": 23,
  "riskLevel": "MEDIUM_RISK",
  "publicTag": ["PUBLIC_TAG.UNKNOWN_USER"]
}
```

### 007

HTTP Request: `GET /app/chains/:chainId/address/:addressId/reviews`

Response Example:

```json
{
  "score": 2.8,
  "reviewData": [
    {
      "id": "T99283100001",
      "transactionId": "992831",
      "chainId": "eth",
      "createdTimestamp": 1675289690,
      "authorAddressId": "392801",
      "content": "This is a review",
      "stars": 3
    },
    {
      "id": "T99283100002",
      "transactionId": "992831",
      "chainId": "eth",
      "createdTimestamp": 1675351393,
      "authorAddressId": "331824",
      "content": "This is a review",
      "stars": 2
    },
    {
      "id": "T93823000002",
      "transactionId": "938230",
      "chainId": "eth",
      "createdTimestamp": 1679589352,
      "authorAddressId": "327923",
      "content": "This is a review",
      "stars": 5
    },
    {
      "id": "T98139400002",
      "transactionId": "981394",
      "chainId": "eth",
      "createdTimestamp": 1684378204,
      "authorAddressId": "322372",
      "content": "This is a review",
      "stars": 1
    }
    //...
  ]
}
```

### 008

HTTP Request: `GET /app/chains/:chainId/address/:addressId/red-flag`

Response Example:

```json
[
  {
    "id": "1300200001",
    "chainId": "isun",
    "chainIcon": "/currencies/isun.svg",
    "addressId": "130020",
    "redFlagType": "RED_FLAG_DETAIL_PAGE.FLAG_TYPE_MULTIPLE_WITHDRAW",
    "createdTimestamp": 1679978900
  },
  {
    "id": "1300200002",
    "chainId": "isun",
    "chainIcon": "/currencies/isun.svg",
    "addressId": "130020",
    "redFlagType": "RED_FLAG_DETAIL_PAGE.FLAG_TYPE_MULTIPLE_RECEIVES",
    "createdTimestamp": 1680183194
  },
  {
    "id": "1300200003",
    "chainId": "isun",
    "chainIcon": "/currencies/isun.svg",
    "addressId": "130020",
    "redFlagType": "RED_FLAG_DETAIL_PAGE.FLAG_TYPE_LARGE_WITHDRAW",
    "createdTimestamp": 1682194724
  },
  {
    "id": "1300200004",
    "chainId": "isun",
    "chainIcon": "/currencies/isun.svg",
    "addressId": "130020",
    "redFlagType": "RED_FLAG_DETAIL_PAGE.FLAG_TYPE_LARGE_WITHDRAW",
    "createdTimestamp": 1682729103
  }
  // ... other red flag
]
```

### 009

HTTP Request: `GET /app/chains/:chainId/addresses/:addressId/interactions`

Parameters: `type` | address/contract/all

Request Example: `/app/chains/isun/addresses/130294/interactions?type=address`

Response Example:

```json
[
  {
    "id": "122134",
    "type": "address",
    "chainId": "eth",
    "createdTimestamp": 167823123,
    "transactionCount": 2
  },
  {
    "id": "129381",
    "type": "address",
    "chainId": "eth",
    "createdTimestamp": 167538231,
    "transactionCount": 3
  },
  {
    "id": "322738",
    "type": "contract",
    "chainId": "eth",
    "createdTimestamp": 1678273194,
    "transactionCount": 2
  },
  {
    "id": "324472",
    "type": "contract",
    "chainId": "eth",
    "createdTimestamp": 1681310427,
    "transactionCount": 1
  }
  //...
]
```

### 010 - contract detail、transaction history

HTTP Request: `GET /app/chains/:chainId/contracts/:contractId`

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
  "transactionData": [
    {
      "id": "930918",
      "createdTimestamp": 1689957331,
      "toAddressId": "329013",
      "status": "SUCCESS"
    },
    {
      "id": "932726",
      "createdTimestamp": 1692977381,
      "toAddressId": "339103",
      "status": "PENDING"
    }
    //...
  ],
  "publicTag": ["PUBLIC_TAG.UNKNOWN_USER"]
}
```

### 011 - evidence detail、transaction history

HTTP Request: `GET /app/chains/:chainId/evidence/:evidenceId`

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
  "transactionData": [
    {
      "id": "918436",
      "chainId": "btc",
      "createdTimestamp": 1682817342,
      "toAddressId": "313823",
      "status": "FAILED"
    },
    {
      "id": "913827",
      "chainId": "btc",
      "createdTimestamp": 1684029313,
      "toAddressId": "309135",
      "status": "SUCCESS"
    }
    //...
  ]
}
```

### 012

HTTP Request: `GET /app/currencies`

Response Example:

```json
[
  {
    "currencyId": "btc",
    "currencyName": "Bitcoin",
    "rank": 1,
    "riskLevel": "HIGH_RISK"
  },
  {
    "currencyId": "eth",
    "currencyName": "Ethereum",
    "rank": 2,
    "riskLevel": "MEDIUM_RISK"
  },
  {
    "currencyId": "isun",
    "currencyName": "iSunCloud",
    "rank": 3,
    "riskLevel": "LOW_RISK"
  },
  {
    "currencyId": "usdt",
    "currencyName": "Tether",
    "rank": 4,
    "riskLevel": "MEDIUM_RISK"
  },
  {
    "currencyId": "bnb",
    "currencyName": "Binace Coin",
    "rank": 5,
    "riskLevel": "LOW_RISK"
  }
  // other currencies
]
```

### 013

HTTP Request: `GET /app/currencies/:currencyId`

Response Example:

```json
{
  "currencyId": "btc",
  "currencyName": "Bitcoin",
  "rank": 1,
  "price": 27755.4,
  "volumeIn24h": 14867304472,
  "unit": "BTC",
  "totalAmount": 19388600,
  "holders": [
    {
      "addressId": "110029",
      "holdingAmount": 248597,
      "holdingPercentage": 1.28,
      "publicTag": ["PUBLIC_TAG.BINANCE_COLDWALLET"]
    },
    {
      "addressId": "110132",
      "holdingAmount": 178010,
      "holdingPercentage": 0.92,
      "publicTag": ["PUBLIC_TAG.BINANCE_COLDWALLET"]
    },
    {
      "addressId": "112840",
      "holdingAmount": 117351,
      "holdingPercentage": 0.61,
      "publicTag": ["PUBLIC_TAG.UNKNOWN_USER"]
    },
    {
      "addressId": "114007",
      "holdingAmount": 93109,
      "holdingPercentage": 0.48,
      "publicTag": ["PUBLIC_TAG.UNKNOWN_USER"]
    },
    {
      "addressId": "115588",
      "holdingAmount": 62352,
      "holdingPercentage": 0.32,
      "publicTag": ["PUBLIC_TAG.UNKNOWN_USER"]
    }
    // other holders
  ],
  "totalTransfers": 48010097,
  "flaggingCount": 24,
  "riskLevel": "HIGH_RISK",
  "transactionHistoryData": [
    {
      "id": "910154",
      "chainId": "btc",
      "createdTimestamp": 1679987093,
      "type": "Crypto Currency",
      "status": "SUCCESS"
    },
    {
      "id": "910785",
      "chainId": "btc",
      "createdTimestamp": 1689787324,
      "type": "Evidence",
      "status": "FAILED"
    }
    // ...other transaction history
  ]
}
```

### 014

HTTP Request: `/app/currencies/[currencyId]/red-flag`

Response Example:

```json
[
  {
    "id": "1183720028",
    "chainId": "btc",
    "addressId": "118372",
    "redFlagType": "RED_FLAG_DETAIL_PAGE.FLAG_TYPE_MULTIPLE_RECEIVES",
    "createdTimestamp": 1679099781
  },
  {
    "id": "1132480029",
    "chainId": "btc",
    "addressId": "113248",
    "redFlagType": "RED_FLAG_DETAIL_PAGE.FLAG_TYPE_LARGE_WITHDRAW",
    "createdTimestamp": 1682172429
  },
  {
    "id": "1182740004",
    "chainId": "btc",
    "addressId": "118274",
    "redFlagType": "RED_FLAG_DETAIL_PAGE.FLAG_TYPE_BLACK_LIST",
    "createdTimestamp": 1689427103
  },
  {
    "id": "1192830192",
    "chainId": "btc",
    "addressId": "119283",
    "redFlagType": "RED_FLAG_DETAIL_PAGE.FLAG_TYPE_MIXING_SERVICE",
    "createdTimestamp": 1689424291
  }
  // ... other red flag
]
```

### 015

HTTP Request: `GET /app/blacklist`

Response Example:

```json
[
  {
    "id": "120008",
    "chainId": "eth",
    "latestActiveTime": 1686710310,
    "flaggingRecords": ["RED_FLAG_DETAIL_PAGE.FLAG_TYPE_HIGH_RISK_LOCATION"],
    "publicTag": ["PUBLIC_TAG.HACKER"]
  },
  {
    "id": "143281",
    "chainId": "usdt",
    "latestActiveTime": 1690283421,
    "flaggingRecords": ["RED_FLAG_DETAIL_PAGE.FLAG_TYPE_LARGE_WITHDRAW", "RED_FLAG_DETAIL_PAGE.FLAG_TYPE_MULTIPLE_WITHDRAW"],
    "publicTag": ["PUBLIC_TAG.HACKER"]
  },
  {
    "id": "117263",
    "chainId": "btc",
    "latestActiveTime": 1682740134,
    "flaggingRecords": ["RED_FLAG_DETAIL_PAGE.FLAG_TYPE_MULTIPLE_TRANSFER", "RED_FLAG_DETAIL_PAGE.FLAG_TYPE_MULTIPLE_RECEIVES"],
    "publicTag": ["PUBLIC_TAG.HACKER"]
  }
  // ...other blacklisted addresses
]
```

### 016

HTTP Request: `GET /app/red-flag`

Response Example:

```json
[
  {
    "id": "1223724980",
    "chainId": "eth",
    "addressId": "122372",
    "redFlagType": "RED_FLAG_DETAIL_PAGE.FLAG_TYPE_LARGE_TRANSFER",
    "createdTimestamp": 1677769870
  },
  {
    "id": "1132480029",
    "chainId": "btc",
    "addressId": "113248",
    "redFlagType": "RED_FLAG_DETAIL_PAGE.FLAG_TYPE_LARGE_WITHDRAW",
    "createdTimestamp": 1682172429
  },
  {
    "id": "1468697785",
    "chainId": "usdt",
    "addressId": "146869",
    "redFlagType": "RED_FLAG_DETAIL_PAGE.FLAG_TYPE_GAMBLING_SITE",
    "createdTimestamp": 1686548904
  },
  {
    "id": "1378976701",
    "chainId": "isun",
    "addressId": "137897",
    "redFlagType": "RED_FLAG_DETAIL_PAGE.FLAG_TYPE_LARGE_DEPOSIT",
    "createdTimestamp": 1690657412
  }
  // ... other red flag
]
```

### 017

HTTP Request: `/app/red-flag`

Response Example:

```json
{
  "id": "1400520038",
  "chainId": "usdt",
  "addressId": "140052",
  "addressHash": "0x1f9840a85d5af5bf1d1762f925bdaddc4201f984",
  "redFlagType": "RED_FLAG_DETAIL_PAGE.FLAG_TYPE_MULTIPLE_WITHDRAW",
  "createdTimestamp": 1686579200,
  "interactedAddressIds": ["140197", "141253", "144282", "149371"],
  "totalAmount": 100,
  "transactionData": [
    {
      "id": "943029",
      "chainId": "btc",
      "createdTimestamp": 1686579229,
      "toAddressId": "123452",
      "status": "SUCCESS"
    },
    {
      "id": "944291",
      "chainId": "btc",
      "createdTimestamp": 1687860718,
      "toAddressId": "181716",
      "status": "PENDING"
    }
    //...
  ]
}
```

### 018 Transaction History of Addresses

HTTP Request: `/app/transactions?address=${address1},${address2},...`
// something went wrong

Response Example:

```json
[
  {
    "id": "916841",
    "chainId": "btc",
    "createdTimestamp": 1678057313,
    "type": "Crypto Currency",
    "status": "SUCCESS"
  },
  {
    "id": "910237",
    "chainId": "btc",
    "createdTimestamp": 1681731057,
    "type": "Evidence",
    "status": "SUCCESS"
  },
  {
    "id": "910237",
    "chainId": "btc",
    "createdTimestamp": 1683905718,
    "type": "Crypto Currency",
    "status": "SUCCESS"
  },
  {
    "id": "919472",
    "chainId": "btc",
    "createdTimestamp": 1689732890,
    "type": "Evidence",
    "status": "FAILED"
  },
  {
    "id": "911837",
    "chainId": "btc",
    "createdTimestamp": 1690209183,
    "type": "Crypto Currency",
    "status": "PENDING"
  }
  // ...other transactions
]
```
