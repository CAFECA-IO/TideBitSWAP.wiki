## API List
1. [Candle Stick Data](#1-candle-stick-data)
2. [Fixed Direction Data](#2-fixed-direction-data)
3. [Volume 24hr](#3-volume-24hr)
4. [Search Token](#4-search-token)
5. [Token List](#5-token-list)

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
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Search Token",
  "payload": {
    "address": "0x3b670fe42b088494f59c08c464cda93ec18b6445",
    "name": "Bitcoin Testnet",
    "symbol": "ttBTC",
    "decimals": 8,
    "totalSupply": "30000",
    "priceToEth": "--",
    "inPoolAmount": "--",
    "timestamp": 0
  },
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
      "address": "0x3b670fe42b088494f59c08c464cda93ec18b6445",
      "name": "Bitcoin Testnet",
      "symbol": "ttBTC",
      "decimals": 8,
      "totalSupply": "30000",
      "priceToEth": "--",
      "inPoolAmount": "--",
      "timestamp": 0
    },
  ]
}
```


