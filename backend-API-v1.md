## API List
1. [Token Price Data](#1-token-price-data)
2. [TVL History](#2-tvl-history)
3. [Volume 24hr](#3-volume-24hr)
4. [Search Token](#4-search-token)
5. [Token List](#5-token-list)
6. [Pool List](#6-pool-list)
7. [Search Pool](#7-search-pool)
8. [Pool Detail](#8-pool-detail)
9. [Address Transaction History](#9-address-transaction-history)
10. [Token Detail](#10-token-detail)
11. [Crypto Rate](#11-crypto-rate)
12. [Fiat Rate](#12-fiat-rate)
13. [Token Transaction History](#13-token-transaction-history)
14. [Pool Transaction History](#14-pool-transaction-history)
15. [Overview](#15-overview)
16. [Pool Price Data](#16-pool-price-data)
17. [Pool Price Data Reciprocal](#17-pool-price-data-reciprocal)
18. [Contract](#18-contract)
19. [Token TVL History](#19-token-tvl-history)
20. [Pool TVL History](#20-pool-tvl-history)
21. [Pool Fee History](#21-pool-fee-history)
22. [Token Volume24hr](#22-token-volume-24hr)
23. [Pool Volume24hr](#23-pool-volume-24hr)
24. [Stake List](#24-stake-list)

### 統一 Response 格式

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Human-readable medium",
  "payload": {}
}
```

### 1. Token Price Data

```
PATH: GET /api/v1/chainId/:chainId/explorer/priceData/:tokenAddress //old

PATH: GET /api/v1/chainId/:chainId/explorer/tokenPriceData/:tokenAddress
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideBitSwap api 0.9.0",
    "success": true,
    "code": "00000000",
    "message": "Price Data",
    "payload": [
        {
            "x": 1638150993503,
            "y": [
                "5464.93",  // open
                "5827.94",  // highest
                "4241.06",  // lowest
                "6654.29"   // close
            ]
        },
        {
            "x": 1638152793503,
            "y": [
                "6654.29",
                "7859.77",
                "5794.99",
                "7039.13"
            ]
        }
    ]
}
```

### 2. TVL History

```
PATH: GET /api/v1/chainId/:chainId/explorer/tvlHistory
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideBitSwap api 0.9.0",
    "success": true,
    "code": "00000000",
    "message": "TVL History",
    "payload": [
        {
            "date": 1634227200000,
            "value": "75.50"
        },
        {
            "date": 1634313600000,
            "value": "74.86"
        }
    ]
}
```

### 3. Volume 24hr


```
PATH: GET /api/v1/chainId/:chainId/explorer/volume24hr
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideBitSwap api 0.9.0",
    "success": true,
    "code": "00000000",
    "message": "Volume 24hr",
    "payload": [
        {
            "date": 1634227200000,
            "value": "75.50"
        },
        {
            "date": 1634313600000,
            "value": "74.86"
        }
    ]
}
```

### 4. Search Token

```
PATH: GET /api/v1/chainId/{chainId}/explorer/searchToken/{tokenAddress}
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideBitSwap api 0.9.0",
    "success": true,
    "code": "00000000",
    "message": "Search Token",
    "payload": {
        "id": "3-0xca917878c84b3e1850479bba83aef77c2cf649cb",
        "chainId": "3",
        "contract": "0xca917878c84b3e1850479bba83aef77c2cf649cb",
        "name": "Wrapped Ether v10",
        "symbol": "WETH10",
        "decimals": 18,
        "totalSupply": "4241770786477413326",
        "priceToEth": "",
        "timestamp": 0
    }
}
```

### 5. Token List

```
PATH: GET /api/v1/chainId/{chainId}/explorer/tokenList
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Token List",
  "payload": [
    {
      "id": "3-0x550443fa736c1881a7522d5a4a2e3f57afe06825",
      "chainId": "3",
      "contract": "0x550443fa736c1881a7522d5a4a2e3f57afe06825",
      "name": "TTB",
      "symbol": "TTB",
      "decimals": 18,
      "totalSupply": "2500000000002500000000125525000000000000000000000",
      "priceToEth": "",
      "timestamp": 0
    },
  ]
}
```

### 6. Pool List

```
PATH: GET /api/v1/chainId/{chainId}/explorer/poolList
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Pool List",
  "payload": [
        {
            "poolContract": "0x63D11c6d79D7FB7cf611b0B142e057a00D7D19E7",
            "token0Contract": "0x786c7cf5d05d8f7792180c1f40e7f79aa10300f6",
            "token1Contract": "0xb97fc2e31b5c9f6901a0daded776a05409feb3df",
            "reserve0": "420090909090909091000",
            "reserve1": "437476317655020223996",
            "decimals": 18,
            "totalSupply": "530725760680039093730"
        }
    ]
}
```

### 7. Search Pool

```
PATH: POST /api/v1/chainId/{chainId}/explorer/searchPool
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "token0Contract": "0x786c7cf5d05d8f7792180c1f40e7f79aa10300f6",
    "token1Contract": "0xb97fc2e31b5c9f6901a0daded776a05409feb3df",
    "create": true
}
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Search Pool",
  "payload":{
        "poolContract": "0x63D11c6d79D7FB7cf611b0B142e057a00D7D19E7",
        "token0Contract": "0x786c7cf5d05d8f7792180c1f40e7f79aa10300f6",
        "token1Contract": "0xb97fc2e31b5c9f6901a0daded776a05409feb3df",
        "reserve0": "420090909090909091000",
        "reserve1": "437476317655020223996",
        "decimals": 18,
        "totalSupply": "530725760680039093730"
    }
}
```

### 8. Pool Detail

```
PATH: GET /api/v1/chainId/{chainId}/explorer/poolDetail/:poolAddress
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideWallet API v1.0.0",
    "success": true,
    "code": "00000000",
    "message": "Pool Detail",
    "payload": {
        "volume": {
            "value": "530631692",
            "value24hrBefore": "530631692"
            "change": "+0.96",
            "today": "2715"
        },
        "tvl": {
            "value": "915793368921",
            "value24hrBefore": "915793368921",
            "change": "-0.54"
        },
        "irr": "3",
        "interest24": "33679453",
        "fee24": {
            "value": "0",
            "value24hrBefore": "0",
            "change": "0"
        },
    }
}
```

### 9. Address Transaction History

```
PATH: GET /api/v1/chainId/{chainId}/explorer/addrTransHistory/:myAddress
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
if type === 0 (swap)
{
    "powerby": "TideWallet API v1.0.0",
    "success": true,
    "code": "00000000",
    "message": "Address Transaction History",
    "payload": [
        {
            "id": "3-0x2cb9929cdcf93bba5629fd627c911cdb3460d4d364ed3893b2eb626847719f26",
            "chainId": "3",
            "transactionHash": "0x2cb9929cdcf93bba5629fd627c911cdb3460d4d364ed3893b2eb626847719f26",
            "type": 0,  //[swap, add, remove]
            "callerAddress": "0xfc657daf7d901982a75ee4ecd4bdcf93bd767ca4",
            "poolContract": "0x3193f15c93b5b68ae0bac5946580fe2b863b3e77",
            "fromTokenContract": "0x5a31bfade25f9dd596bf8915d142e9a5673694bf",
            "toTokenContract": "0xca917878c84b3e1850479bba83aef77c2cf649cb",
            "amountIn": "1000000000000000000",
            "amountOut": "23834840271461",
            "share": "",
            "timestamp": 1638437994
        },
    ]
}

if type === 1 (add) or 2 (remove)
{
    "powerby": "TideWallet API v1.0.0",
    "success": true,
    "code": "00000000",
    "message": "Address Transaction History",
    "payload": [
        {
            "id": "3-0x2cb9929cdcf93bba5629fd627c911cdb3460d4d364ed3893b2eb626847719f26",
            "chainId": "3",
            "transactionHash": "0x2cb9929cdcf93bba5629fd627c911cdb3460d4d364ed3893b2eb626847719f26",
            "type": 1,  //[swap, add, remove]
            "callerAddress": "0xfc657daf7d901982a75ee4ecd4bdcf93bd767ca4",
            "poolContract": "0x3193f15c93b5b68ae0bac5946580fe2b863b3e77",
            "token0Contract": "0x5a31bfade25f9dd596bf8915d142e9a5673694bf",
            "token1Contract": "0xca917878c84b3e1850479bba83aef77c2cf649cb",
            "token0AmountIn": "1000000000000000000",
            "token0AmountOut": "0",
            "token1AmountIn": "23834840271461",
            "token1AmountOut": "0",
            "share": "3456789",
            "timestamp": 1638437994
        },
    ]
}
```

### 10. Token Detail

```
PATH: GET /api/v1/chainId/{chainId}/explorer/tokenDetail/:tokenAddress
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideWallet API v1.0.0",
    "success": true,
    "code": "00000000",
    "message": "Token Detail",
    "payload": {
        "price": {
            "value": "774714.560416521",
            "change": "+0.0228090663654679536"
        },
        "priceToEth": {
            "value": "200",
            "change": "+0"
        },
        "volume": {
            "value": "0",
            "change": "+0",
            "today": "0"
        },
        "swap7Day": "10016.00177907508",
        "fee24": {
            "value": "0",
            "value24hrBefore": "0",
            "change": "0"
        },
        "poolList": [
            {
                "poolContract": "0x2f4b1e263e9d69c1d62c94325299685ce9fed184",
                "token0Contract": "0x8aecc307d324498be3fd149ab5d93179599eb721",
                "token1Contract": "0xca917878c84b3e1850479bba83aef77c2cf649cb",
                "reserve0": "1000000000000000",
                "reserve1": "200000000000000000",
                "decimals": 18,
                "totalSupply": "14142135623730950"
            },
            {
                "poolContract": "0x8b8e5b5242746528414db44b24899717177e7933",
                "token0Contract": "0x8aecc307d324498be3fd149ab5d93179599eb721",
                "token1Contract": "0xca081864a109d6bb6673f0d54998eecf3129bf75",
                "reserve0": "202581617959839803",
                "reserve1": "101292186288809092",
                "decimals": 18,
                "totalSupply": "143246993786282183"
            }
        ],
        "tvl": {
            "value": "4111632.35919679606",
            "change": "+0.00488311279796070833"
        }
    }
}
```

### 11. Crypto Rate

```
PATH: GET /api/v1/rate/crypto
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideWallet API v1.0.0",
    "success": true,
    "code": "00000000",
    "message": "Crypto Currency Rate",
    "payload": [
        {
            "name": "ETH",
            "rate": "4678.229083048072"
        }
    ]
}
```

### 12. Fiat Rate


```
PATH: GET /api/v1/rate/fiat
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideWallet API v1.0.0",
    "success": true,
    "code": "00000000",
    "message": "Fiat Rate",
    "payload": [
        {
            "name": "USD",
            "rate": "1"
        },
        {
            "name": "CNY",
            "rate": "0.15649972880130175375"
        },
        {
            "name": "TWD",
            "rate": "0.0361598264328331224"
        },
        {
            "name": "HKD",
            "rate": "0.1273549086964382571"
        },
        {
            "name": "JPY",
            "rate": "0.00876152594467546556"
        },
        {
            "name": "EUR",
            "rate": "1.12746338817573675646"
        }
    ]
}
```

### 13. Token Transaction History

```
PATH: GET /api/v1/chainId/{chainId}/explorer/tokenHistroy/:tokenAddress
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
if type === 0 (swap)
{
    "powerby": "TideWallet API v1.0.0",
    "success": true,
    "code": "00000000",
    "message": "Token Transaction History",
    "payload": [
        {
            "id": "3-0x2cb9929cdcf93bba5629fd627c911cdb3460d4d364ed3893b2eb626847719f26",
            "chainId": "3",
            "transactionHash": "0x2cb9929cdcf93bba5629fd627c911cdb3460d4d364ed3893b2eb626847719f26",
            "type": 0,  //[swap, add, remove]
            "callerAddress": "0xfc657daf7d901982a75ee4ecd4bdcf93bd767ca4",
            "poolContract": "0x3193f15c93b5b68ae0bac5946580fe2b863b3e77",
            "fromTokenContract": "0x5a31bfade25f9dd596bf8915d142e9a5673694bf",
            "toTokenContract": "0xca917878c84b3e1850479bba83aef77c2cf649cb",
            "amountIn": "1000000000000000000",
            "amountOut": "23834840271461",
            "share": "",
            "timestamp": 1638437994
        },
    ]
}

if type === 1 (add) or 2 (remove)
{
    "powerby": "TideWallet API v1.0.0",
    "success": true,
    "code": "00000000",
    "message": "Token Transaction History",
    "payload": [
        {
            "id": "3-0x2cb9929cdcf93bba5629fd627c911cdb3460d4d364ed3893b2eb626847719f26",
            "chainId": "3",
            "transactionHash": "0x2cb9929cdcf93bba5629fd627c911cdb3460d4d364ed3893b2eb626847719f26",
            "type": 1,  //[swap, add, remove]
            "callerAddress": "0xfc657daf7d901982a75ee4ecd4bdcf93bd767ca4",
            "poolContract": "0x3193f15c93b5b68ae0bac5946580fe2b863b3e77",
            "token0Contract": "0x5a31bfade25f9dd596bf8915d142e9a5673694bf",
            "token1Contract": "0xca917878c84b3e1850479bba83aef77c2cf649cb",
            "token0AmountIn": "1000000000000000000",
            "token0AmountOut": "0",
            "token1AmountIn": "23834840271461",
            "token1AmountOut": "0",
            "share": "3456789",
            "timestamp": 1638437994
        },
    ]
}
```

### 14. Pool Transaction History

```
PATH: GET /api/v1/chainId/{chainId}/explorer/poolHistroy/:poolAddress
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
if type === 0 (swap)
{
    "powerby": "TideWallet API v1.0.0",
    "success": true,
    "code": "00000000",
    "message": "Pool Transaction History",
    "payload": [
        {
            "id": "3-0x2cb9929cdcf93bba5629fd627c911cdb3460d4d364ed3893b2eb626847719f26",
            "chainId": "3",
            "transactionHash": "0x2cb9929cdcf93bba5629fd627c911cdb3460d4d364ed3893b2eb626847719f26",
            "type": 0,  //[swap, add, remove]
            "callerAddress": "0xfc657daf7d901982a75ee4ecd4bdcf93bd767ca4",
            "poolContract": "0x3193f15c93b5b68ae0bac5946580fe2b863b3e77",
            "fromTokenContract": "0x5a31bfade25f9dd596bf8915d142e9a5673694bf",
            "toTokenContract": "0xca917878c84b3e1850479bba83aef77c2cf649cb",
            "amountIn": "1000000000000000000",
            "amountOut": "23834840271461",
            "share": "",
            "timestamp": 1638437994
        },
    ]
}

if type === 1 (add) or 2 (remove)
{
    "powerby": "TideWallet API v1.0.0",
    "success": true,
    "code": "00000000",
    "message": "Pool Transaction History",
    "payload": [
        {
            "id": "3-0x2cb9929cdcf93bba5629fd627c911cdb3460d4d364ed3893b2eb626847719f26",
            "chainId": "3",
            "transactionHash": "0x2cb9929cdcf93bba5629fd627c911cdb3460d4d364ed3893b2eb626847719f26",
            "type": 1,  //[swap, add, remove]
            "callerAddress": "0xfc657daf7d901982a75ee4ecd4bdcf93bd767ca4",
            "poolContract": "0x3193f15c93b5b68ae0bac5946580fe2b863b3e77",
            "token0Contract": "0x5a31bfade25f9dd596bf8915d142e9a5673694bf",
            "token1Contract": "0xca917878c84b3e1850479bba83aef77c2cf649cb",
            "token0AmountIn": "1000000000000000000",
            "token0AmountOut": "0",
            "token1AmountIn": "23834840271461",
            "token1AmountOut": "0",
            "share": "3456789",
            "timestamp": 1638437994
        },
    ]
}
```

### 15. Overview

```
PATH: GET /api/v1/chainId/{chainId}/explorer/overview
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideWallet API v1.0.0",
    "success": true,
    "code": "00000000",
    "message": "Overview",
    "payload": {
        "volume": {
            "value": "322067",
            "value24hrBefore": "530631692"
            "change": "-0.99"
        },
        "tvl": {
            "value": "44639490501189",
            "value24hrBefore": "42199809912910",
            "change": "0.57"
        },
        "fee24": {
            "value": "0",
            "value24hrBefore": "0",
            "change": "0"
        }
    }
}
```

### 16. Pool Price Data

```
PATH: GET /api/v1/chainId/:chainId/explorer/poolPriceData/:poolContract
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideBitSwap api 0.9.0",
    "success": true,
    "code": "00000000",
    "message": "Pool Price Data",
    "payload": [
        {
            "x": 1638150993503,
            "y": [
                "5464.93",  // open
                "5827.94",  // highest
                "4241.06",  // lowest
                "6654.29"   // close
            ]
        },
        {
            "x": 1638152793503,
            "y": [
                "6654.29",
                "7859.77",
                "5794.99",
                "7039.13"
            ]
        }
    ]
}
```

### 17. Pool Price Data Reciprocal

```
PATH: GET /api/v1/chainId/:chainId/explorer/poolPriceData/:poolContract/r
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideBitSwap api 0.9.0",
    "success": true,
    "code": "00000000",
    "message": "Pool Price Data Reciprocal",
    "payload": [
        {
            "x": 1638150993503,
            "y": [
                "5464.93",  // open
                "5827.94",  // highest
                "4241.06",  // lowest
                "6654.29"   // close
            ]
        },
        {
            "x": 1638152793503,
            "y": [
                "6654.29",
                "7859.77",
                "5794.99",
                "7039.13"
            ]
        }
    ]
}
```

### 18. Contract

```
PATH: GET /api/v1/chainId/:chainId/contracts
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideBitSwap api 0.9.0",
    "success": true,
    "code": "00000000",
    "message": "Contract",
    "payload": {
        "weth": "0xB1d331b30e2DE2202136e9d9131Dc5ddFfbE8E28",
        "factory": "0xB1d331b30e2DE2202136e9d9131Dc5ddFfbE8E28"
    }
}
```

### 19. Token TVL History

```
PATH: GET /api/v1/chainId/:chainId/explorer/tokenTvlHistory/:tokenAddress
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideBitSwap api 0.9.0",
    "success": true,
    "code": "00000000",
    "message": "Token Tvl History",
    "payload": [
        {
            "date": 1634227200000,
            "value": "75.50"
        },
        {
            "date": 1634313600000,
            "value": "74.86"
        }
    ]
}
```

### 20. Pool TVL History

```
PATH: GET /api/v1/chainId/:chainId/explorer/poolTvlHistory/:poolContract
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideBitSwap api 0.9.0",
    "success": true,
    "code": "00000000",
    "message": "Pool Tvl History",
    "payload": [
        {
            "date": 1634227200000,
            "value": "75.50"
        },
        {
            "date": 1634313600000,
            "value": "74.86"
        }
    ]
}
```

### 21. Pool Fee History

```
PATH: GET /api/v1/chainId/:chainId/explorer/poolFeeHistory/:poolContract
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideBitSwap api 0.9.0",
    "success": true,
    "code": "00000000",
    "message": "Pool Fee History",
    "payload": [
        {
            "date": 1634227200000,
            "value": "75.50"
        },
        {
            "date": 1634313600000,
            "value": "74.86"
        }
    ]
}
```

### 22. Token Volume 24hr


```
PATH: GET /api/v1/chainId/:chainId/explorer/tokenVolume24hr/:tokenAddress
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideBitSwap api 0.9.0",
    "success": true,
    "code": "00000000",
    "message": "Token Volume 24hr",
    "payload": [
        {
            "date": 1634227200000,
            "value": "75.50"
        },
        {
            "date": 1634313600000,
            "value": "74.86"
        }
    ]
}
```

### 23. Pool Volume 24hr

```
PATH: GET /api/v1/chainId/:chainId/explorer/poolVolume24hr/:poolContract
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideBitSwap api 0.9.0",
    "success": true,
    "code": "00000000",
    "message": "Pool Volume 24hr",
    "payload": [
        {
            "date": 1634227200000,
            "value": "75.50"
        },
        {
            "date": 1634313600000,
            "value": "74.86"
        }
    ]
}
```

### 24. Stake List

```
PATH: GET /api/v1/chainId/{chainId}/explorer/stakeList?from=203&limit=20
```

#### Request Format

HEADERS:

```
(none)
```

BODY:

```
(empty)
```

#### Response Format

HEADERS:

```
(none)
```

BODY:

```json
{
    "powerby": "TideWallet API v1.0.0",
    "success": true,
    "code": "00000000",
    "message": "Stake List",
    "payload": [
        {
            "id": "3-0x63D11c6d79D7FB7cf611b0B142e057a00D7D19E7",
            "chainId": "3",
            "contract": "0x63D11c6d79D7FB7cf611b0B142e057a00D7D19E7",
            "index": "203",
            "stakedToken": {
                "contract": "0xb97fc2e31b5c9f6901a0daded776a05409feb3df",
                "decimals": 18,
                "iconSrc": "https://swap.tidebit.network/static/media/erc20.49e225fa.png",
                "symbol": "WOOP",
            },
            "rewardToken": {
                "contract": "0xb97fc2e31b5c9f6901a0daded776a05409feb3df",
                "decimals": 18,
                "iconSrc": "https://swap.tidebit.network/static/media/erc20.49e225fa.png",
                "symbol": "WOOP",
            },
            "totalStaked": "420090909090909091000",
            "poolLimitPerUser": "1000000000000000000",
            "APY": "0.57",
            "end": "15659300",
            "endsIn": "2345",
            "projectSite": "https://swap.tidebit.network/",
            "isLive": true,
        },
        {
            "id": "3-0x73feaa1eE314F8c655E354234017bE2193C9E24E",
            "chainId": "3",
            "contract": "0x73feaa1eE314F8c655E354234017bE2193C9E24E",
            "index": "198",
            "stakedToken": {
                "contract": "0xb97fc2e31b5c9f6901a0daded776a05409feb3df",
                "decimals": 18,
                "iconSrc": "https://swap.tidebit.network/static/media/erc20.49e225fa.png",
                "symbol": "WOOP",
            },
            "rewardToken": {
                "contract": "0xb97fc2e31b5c9f6901a0daded776a05409feb3df",
                "decimals": 18,
                "iconSrc": "https://swap.tidebit.network/static/media/erc20.49e225fa.png",
                "symbol": "WOOP",
            },
            "totalStaked": "420090909090909091000",
            "poolLimitPerUser": "1000000000000000000",
            "APY": "0.57",
            "end": "11659300",
            "endsIn": "0",
            "projectSite": "https://swap.tidebit.network/",
            "isLive": false,
        }
    ]
}
```

