# Tables 
| Table Name            | Version       |
| --------------------- | ------------- |
| block_timestamp       | v1.0.0        |
| crypto_rate_to_usd    | v1.0.0        |
| migrations            | v1.0.0        |
| overviewHistory       | v1.0.0        |
| pool                  | v1.0.0        |
| pool_detail_history   | v1.0.0        |
| pool_price            | v1.0.0        |
| sqlite_sequence       | v1.0.0        |
| token                 | v1.0.0        |
| token_detail_history  | v1.0.0        |
| token_price           | v1.0.0        |
| transactionHistory    | v1.0.0        |

## block_timestamp
| Index         | Column Name   | Data Type     | Nullable      | Foreign Key   |
| ------------- | ------------- | ------------- | ------------- | ------------- | 
| primary       | id            | TEXT          | false         |               |
|               | chainId       | TEXT          | false         |               |
|               | blockNumber   | TEXT          | false         |               |
|               | timestamp     | INTEGER       | false         |               |
|               | isParsed      | INTEGER       | false         |               |

## crypto_rate_to_usd
| Index         | Column Name   | Data Type     | Nullable      | Foreign Key   |
| ------------- | ------------- | ------------- | ------------- | ------------- | 
| primary       | id            | INTEGER       | false         |               |
|               | chainId       | TEXT          | false         |               |
|               | rate          | TEXT          | false         |               |
|               | timestamp     | INTEGER       | false         |               |

## migrations
| Index         | Column Name   | Data Type     | Nullable      | Foreign Key   |
| ------------- | ------------- | ------------- | ------------- | ------------- | 
| primary       | id            | INTEGER       | false         |               |
|               | file_name     | VARCHAR (255) | false         |               |
|               | run_on        | datetime      | false         |               |

## overviewHistory
| Index         | Column Name       | Data Type     | Nullable      | Foreign Key   |
| ------------- | ----------------- | ------------- | ------------- | ------------- | 
| primary       | id                | INTEGER       | false         |               |
|               | chainId           | TEXT          | false         |               |
|               | timestamp         | INTEGER       | false         |               |
|               | volumeValue       | TEXT          | true          |               |
|               | volume24hrBefore  | TEXT          | true          |               |
|               | volumeChange      | TEXT          | true          |               |
|               | tvlValue          | TEXT          | true          |               |
|               | tvl24hrBefore     | TEXT          | true          |               |
|               | tvlChange         | TEXT          | true          |               |
|               | fee24             | TEXT          | true          |               |
|               | volumeToday       | TEXT          | true          |               |

## pool
| Index         | Column Name       | Data Type     | Nullable      | Foreign Key   |
| ------------- | ----------------- | ------------- | ------------- | ------------- | 
| primary       | id                | TEXT          | false         |               |
|               | chainId           | TEXT          | false         |               |
|               | contract          | TEXT          | false         |               |
|               | factoryContract   | TEXT          | false         |               |
|               | factoryIndex      | INTEGER       | false         |               |
|               | decimals          | INTEGER       | false         |               |
|               | totalSupply       | TEXT          | false         |               |
|               | token0Contract    | TEXT          | false         |token.contract |
|               | token1Contract    | TEXT          | false         |token.contract |
|               | timestamp         | INTEGER       | false         |               |

## pool_detail_history
| Index         | Column Name       | Data Type     | Nullable      | Foreign Key   |
| ------------- | ----------------- | ------------- | ------------- | ------------- | 
| primary       | id                | INTEGER       | false         |               |
|               | chainId           | TEXT          | false         |               |
|               | contract          | TEXT          | false         | pool.contract |
|               | timestamp         | INTEGER       | false         |               |
|               | volumeValue       | TEXT          | true          |               |
|               | volume24hrBefore  | TEXT          | true          |               |
|               | volumeChange      | TEXT          | true          |               |
|               | tvlValue          | TEXT          | true          |               |
|               | tvl24hrBefore     | TEXT          | true          |               |
|               | tvlChange         | TEXT          | true          |               |
|               | irr               | TEXT          | true          |               |
|               | interest24        | TEXT          | true          |               |
|               | fee24             | TEXT          | true          |               |
|               | volumeToday       | TEXT          | true          |               |

## pool_price
| Index         | Column Name       | Data Type     | Nullable      | Foreign Key                        |
| ------------- | ----------------- | ------------- | ------------- | ---------------------------------- | 
| primary       | id                | TEXT          | false         |                                    |
|               | chainId           | TEXT          | false         |                                    |
|               | contract          | TEXT          | false         | pool.contract                      |
|               | transactionHash   | TEXT          | false         | transactionHistory.transactionHash |
|               | timestamp         | INTEGER       | false         |                                    |
|               | token0Amount      | TEXT          | false         |                                    |
|               | token1Amount      | TEXT          | false         |                                    |

## sqlite_sequence
| Index         | Column Name   | Data Type     | Nullable      | Foreign Key   |
| ------------- | ------------- | ------------- | ------------- | ------------- | 
|               | name          | empty         | true          |               |
|               | seq           | empty         | true          |               |

## token
| Index         | Column Name       | Data Type     | Nullable      | Foreign Key   |
| ------------- | ----------------- | ------------- | ------------- | ------------- | 
| primary       | id                | TEXT          | false         |               |
|               | chainId           | TEXT          | false         |               |
|               | contract          | TEXT          | false         |               |
|               | name              | TEXT          | false         |               |
|               | symbol            | TEXT          | false         |               |
|               | decimals          | INTEGER       | false         |               |
|               | totalSupply       | TEXT          | false         |               |
|               | priceToEth        | TEXT          | true          |               |
|               | timestamp         | INTEGER       | false         |               |
|               | icon              | TEXT          | false         |               |

## token_detail_history
| Index         | Column Name       | Data Type     | Nullable      | Foreign Key    |
| ------------- | ----------------- | ------------- | ------------- | -------------- | 
| primary       | id                | INTEGER       | false         |                |
|               | chainId           | TEXT          | false         | token.contract |
|               | contract          | TEXT          | false         |                |
|               | timestamp         | INTEGER       | false         |                |
|               | priceValue        | TEXT          | true          |                |
|               | priceChange       | TEXT          | true          |                |
|               | priceToEthValue   | TEXT          | true          |                |
|               | priceToEthChange  | TEXT          | true          |                |
|               | volumeValue       | TEXT          | true          |                |
|               | volumeChange      | TEXT          | true          |                |
|               | swap7Day          | TEXT          | true          |                |
|               | fee24             | TEXT          | true          |                |
|               | tvlValue          | TEXT          | true          |                |
|               | tvlChange         | TEXT          | true          |                |
|               | volumeToday       | TEXT          | true          |                |

## token_price
| Index         | Column Name       | Data Type     | Nullable      | Foreign Key    |
| ------------- | ----------------- | ------------- | ------------- | -------------- | 
| primary       | id                | INTEGER       | false         |                |
|               | chainId           | TEXT          | false         |                |
|               | contract          | TEXT          | false         | token.contract |
|               | priceToEth        | TEXT          | false         |                |
|               | timestamp         | INTEGER       | false         |                |

## transactionHistory
| Index         | Column Name       | Data Type     | Nullable      | Foreign Key    |
| ------------- | ----------------- | ------------- | ------------- | -------------- | 
| primary       | id                | TEXT          | false         |                |
|               | chainId           | TEXT          | false         |                |
|               | transactionHash   | TEXT          | false         |                |
|               | type              | INTEGER       | false         |                |
|               | callerAddress     | TEXT          | false         |                |
|               | poolContract      | TEXT          | false         | pool.contract  |
|               | token0Contract    | TEXT          | false         | token.contract |
|               | token1Contract    | TEXT          | false         | token.contract |
|               | token0AmountIn    | TEXT          | true          |                |
|               | token0AmountOut   | TEXT          | true          |                |
|               | token1AmountIn    | TEXT          | true          |                |
|               | token1AmountOut   | TEXT          | true          |                |
|               | share             | TEXT          | true          |                |
|               | timestamp         | INTEGER       | false         |                |

## stake
| Index         | Column Name       | Data Type     | Nullable      | Foreign Key    | Description  |
| ------------- | ----------------- | ------------- | ------------- | -------------- | ------------ |
| primary       | id                | TEXT          | false         |                |              |
|               | chainId           | TEXT          | false         |                |              |
|               | contract          | TEXT          | false         |                |              |
|               | factoryContract   | TEXT          | false         |                |              |
|               | factoryIndex      | INTEGER       | false         |                |              |
|               | rewardToken       | TEXT          | false         | token.contract |              |
|               | stakedToken       | TEXT          | false         | token.contract |              |
|               | rewardPerBlock    | TEXT          | false         |                |              |
|               | totalStaked       | TEXT          | false         |                |              |
|               | hasUserLimit      | BOOLEAN       | false         |                |              |
|               | poolLimitPerUser  | TEXT          | false         |                |              |
|               | APY               | TEXT          | false         |                |              |
|               | start             | TEXT          | false         |                |              |
|               | end               | TEXT          | false         |                |              |
|               | projectSite       | TEXT          | false         |                |              |
|               | state             | INTEGER       | false         |                | 0: isLive, 1: isFinished but staked token != 0, 2: isFinished and staked token == 0 |

# History
- v1.0.0 2021-12-21