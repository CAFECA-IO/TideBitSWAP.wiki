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
        "inPoolAmount": "",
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
      "inPoolAmount": "",
      "timestamp": 0
    },
  ]
}
```


