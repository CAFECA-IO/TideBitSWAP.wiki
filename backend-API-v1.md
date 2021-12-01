## API List
1. [Price Data](#1-price-data)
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

### 1. Price Data

```
PATH: GET /api/v1/chainId/:chainId/explorer/priceData/:tokenAddress 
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
    "token1Contract": "0xb97fc2e31b5c9f6901a0daded776a05409feb3df"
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
            "value": "5.30m",
            "change": "+0.96"
        },
        "tvl": {
            "value": "9.57m",
            "change": "-0.54"
        },
        "irr": "3",
        "interest24": "3.37m"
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
{
    "powerby": "TideWallet API v1.0.0",
    "success": true,
    "code": "00000000",
    "message": "Address Transaction History",
    "payload": [
        {
            "id": 1,
            "transactionHash": "0x8d5e3f8cd3ce1b24394ad2682448fc5abb476df2382ecb972690d140efb50280",
            "type": 0,
            "from": "0x1270a0aad453a315c5ab99397d88121c34453eb4",
            "token0Contract": "0x786c7cf5d05d8f7792180c1f40e7f79aa10300f6",
            "token1Contract": "0xb97fc2e31b5c9f6901a0daded776a05409feb3df",
            "token0AmountIn": "10000000000000000000",
            "token0AmountOut": "0",
            "token1AmountIn": "0",
            "token1AmountOut": "10635785359615621360",
            "timestamp": "1638176626"
        }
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
            "value": "2.46m",
            "change": "+0.61"
        },
        "volume": {
            "value": "5.30m",
            "change": "+0.96"
        },
    }
}
```

### 11. Crypto Rate

```
PATH: GET /api/v1/rate/crypto/chainId/:chainId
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
    "payload": {
        "name": "ETH",
        "rate": "4678.229083048072"
    }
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

