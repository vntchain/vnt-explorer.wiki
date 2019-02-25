# VNT轻客户端系统设计文档



轻客户端在功能上，分为三个：

1. 区块链基础浏览

2. 开发者指南

3. 钱包



## 一、数据库设计

需要通过关系型数据库记录链上信息，有如下三个表：



### 区块表blocks

| 字段名      | 说明     | 类型   | 特性                                     |
| ----------- | -------- | ------ | ---------------------------------------- |
| number      | 区块高度 | 整形   | 主键                                     |
| timestamp   | 时间戳   | 时间   |                                          |
| txCount     | 交易个数 | 整形   |                                          |
| hash        | 哈希值   | 字符串 | 建索引                                   |
| parentHash  | 父哈希值 | 字符串 | 外键blocks.hash                          |
| producer    | 出块者   | 字符串 | 外键accounts.address                     |
| size        | 容量     | 整形   |                                          |
| gasUsed     | 燃料费用 | 整形   |                                          |
| gasLimit    | 燃料限制 | 整形   |                                          |
| blockReward | 区块奖励 | 整形   | 该字段需要从交易中恢复出来存下来,单位wei |
| extraData   | 额外数据 | 字符串 |                                          |

------

### 交易表transactions

| 字段名      | 说明           | 类型   | 特性                                     |
| ----------- | -------------- | ------ | ---------------------------------------- |
| id          | 主键           | 整形   | 主键                                     |
| hash        | 哈希值         | 字符串 | 建索引                                   |
| blockNumber | 区块号         | 整形   | 外键blocks.number                        |
| timestamp   | 时间戳         | 时间   | 实际上是blocks.timestamp                 |
| from        | 发送发         | 字符串 | 外键accounts.hash                        |
| to          | 接收方         | 字符串 | 外键accounts.hash，有可能是一个合约地址  |
| value       | 价值           | 整形   |                                          |
| gasLimit    | 燃料限制       | 整形   |                                          |
| gasPrice    | 燃料价格       | 整形   |                                          |
| gasUsed     | 燃料消耗       | 整形   |                                          |
| nonce       | nonce值        | 整形   |                                          |
| index       | 交易序号       | 整形   |                                          |
| input       | 输入           | 字符串 | 合约调用的input，可以用来解析出代币合约  |
| isToken     | 是否是代币交易 | bool   | 需要根据to字段来判断                     |
| tokenTo     | 代币接收者     | 字符串 | 外键accounts.hash，通过input字段解析出来 |
| tokenAmount | 代币转账额     | 整形   | 通过input字段解析出来                    |

------

### 账户表accounts

| 字段名         | 说明                                         | 类型   | 特性                  |
| -------------- | -------------------------------------------- | ------ | --------------------- |
| id             | 主键                                         | 整形   | 主键                  |
| address        | 地址hash                                     | 字符串 | 建索引                |
| vname          | 地址别称，通过域名系统注册的名称             | 字符串 | 建索引                |
| balance        | 余额，需要从交易中恢复，单位为wei            | 整形   |                       |
| txCount        | 交易数量，包括普通交易与代币交易，需实时更新 | 整形   |                       |
| isContract     | 是否是合约                                   | bool   |                       |
| contractName   | 合约名称                                     | 字符串 |                       |
| contractOwner  | 合约创建者                                   | 字符串 | 外键accounts.address  |
| code           | 合约源代码                                   | 字符串 |                       |
| abi            | abi json代码                                 | 字符串 |                       |
| home           | 合约官网                                     | 字符串 |                       |
| initTx         | 合约创建交易hash                             | 字符串 | 外键transactions.hash |
| isToken        | 是否是代币合约                               | bool   |                       |
| tokenType      | 代币种类：erc20, erc21, erc720, erc721等等   | bool   |                       |
| tokenSymbol    | 代币符号                                     | 字符串 |                       |
| tokenLogo      | 代币logo图片地址                             | 字符串 |                       |
| tokenAmount    | 代币总量                                     | 整型   |                       |
| tokenAcctCount | 持有者数量                                   | 整形   |                       |
| firstBlock     | 最先出现的区块                               | 整形   |                       |
| lastBlock      | 最后出现的区块                               | 整形   |                       |

------

### 代币余额表tokenbalances

| 字段名       | 说明                                   | 类型   | 特性                 |
| ------------ | -------------------------------------- | ------ | -------------------- |
| id           | 主键                                   | 整形   | 主键                 |
| address      | 账户地址hash                           | 字符串 | 外键accounts.address |
| tokenAddress | 代币地址                               | 字符串 | 外键accounts.address |
| balance      | 余额，需要从代币交易中恢复，并实时更新 | 整形   |                      |

------

### 超级节点表nodes

| 字段名  | 说明         | 类型   | 特性                 |
| ------- | ------------ | ------ | -------------------- |
| id      | 主键         | 整形   | 主键                 |
| address | 节点地址hash | 字符串 | 外键accounts.address |
| vname   | 节点名称     | 字符串 |                      |
| home    | 官方网站     | 字符串 |                      |
| logo    | 节点logo网址 | 字符串 |                      |
| ip      | 节点ip地址   | 字符串 |                      |
| status  | 节点状态     | 整形   |                      |
| votes   | 票数         | 整形   |                      |

------

### 网络表 networks

这个表格不需要，通过配置文件来做。

| 字段名    | 说明     | 类型   | 特性 |
| --------- | -------- | ------ | ---- |
| id        | 主键     | 整形   | 主键 |
| networkId | 网络编号 | 整形   |      |
| vname     | 网络名称 | 字符串 |      |
| rpc       | rpc链接  | 字符串 |      |
| ws        | ws链接   | 字符串 |      |



## 二、接口设计

### 前置说明

- 接口采用rest技术。

- 返回结果为json格式，结构包含三个字段：
  - ok：表示结果是否正常，1正常，0异常
  - error：如果ok=0，就需要error字段，error字段包含：
    - msg：出错文字提示，例如：区块不存在
    - code：1。（可以在后台维护一些error，提前定义好其msg和code，用的时候直接使用）
  - data：数据字段

### 1. 区块链网络相关

#### 获取网络列表

**接口**

`GET /v1/networks`

**参数**

- url参数：无
- query参数：无
- body参数：无

**返回**

```json
{
    "ok": 1,
    "err": null,
    "data": [
        {
            "id": 1,
            "number": 100,
            "name": "Main net",
        },
        {
            "id": 2,
            "number": 521,
            "name": "Test net",
        }
    ]
}
```

------

#### 获取网络概览

**接口**

GET /v1/networks/:number/stats

**参数**

- url参数
  - "number": 网络number
- query参数：无
- body参数：无

**返回**

```json
{
    "ok": 1,
    "err": null,
    "data": {
        "blockHeight": 7047657,
        "txCount": 657657456,
        "currTps": 1000,
        "topTps": 2000,
        "accoutCount": 453242,
        "superNode": 21,
        "candiNode": 100
    }
}
```

------

### 2. 区块相关

#### 获取区块列表

**接口**

GET /v1/blocks

**参数**

- url参数：无
- query参数
  - offset: 分页起码位置
  - page：分布大小
  - order：基于区块号的排序顺序，取值为desc或asc，默认为desc
  - fields：获取的字段列表，如区块链概览页中的区块列表需要字段为"number,txCount,blockReward,producer,timestamp"。对于字段中的外键，比方说producer，需在后台做关联查询。
- body参数：无

**返回**

```json
{
    "ok": 1,
    "err": null,
    "data": [{
		"number": 7047657,
        "timestamp": 1550811455144,
        "txCount": 2000,
        "hash": "0x19b685a1b66b4bd65660dbfd274721c2dda8a66a20c8fda8d4150c9a6474569d",
        "parentHash": "0x19b685a1b66b4bd65660dbfd274721c2dda8a66a20c8fda8d4150c9a6474569d",
        "producer": {
            "address": "0x22a305607F87f4a3Aab613c4f6b84b9BAa3E9Dc4",
            "vname": "F2Pool_2"
        },
        "size": 232323,
        "gasUsed": 233000,
        "gasLimit": 900000,
        "blockReward": 2000000000000,
        "extradata": "0x6e616e6f706f6f6c2e6f7267"
    }, {
		"number": 7047656,
        "timestamp": 1550811454144,
        "txCount": 2000,
        "hash": "0x19b685a1b66b4bd65660dbfd274721c2dda8a66a20c8fda8d4150c9a6474569d",
        "parentHash": "0x19b685a1b66b4bd65660dbfd274721c2dda8a66a20c8fda8d4150c9a6474569d",
        "producer": {
            "address": "0x22a305607F87f4a3Aab613c4f6b84b9BAa3E9Dc4",
            "vname": "F2Pool_2"
        },
        "size": 232323,
        "gasUsed": 233000,
        "gasLimit": 900000,
        "blockReward": 2000000000000,
        "extradata": "0x6e616e6f706f6f6c2e6f7267"
    }]
}
```

------

#### 获取区块总数

**接口**

GET /v1/blocks/count

**参数**

- url参数：无
- query参数：无
- body参数：无

返回

```json
{
    "ok": 1,
    "err": null,
    "data": 1000000
}
```

------

#### 获取区块详情

**接口**

GET /v1/block/:number_or_hash

**参数**

- url参数
  - number_or_hash：区块号或区块哈希
- query参数
  - fields：获取的字段列表。对于字段中的外键，比方说producer，需在后台做关联查询。
- body参数：无

**返回**

```json
{
    "ok": 1,
    "err": null,
    "data": {
        "number": 7047657,
        "timestamp": 1550811455144,
        "txCount": 2000,
        "hash": "0x19b685a1b66b4bd65660dbfd274721c2dda8a66a20c8fda8d4150c9a6474569d",
        "parentHash": "0x19b685a1b66b4bd65660dbfd274721c2dda8a66a20c8fda8d4150c9a6474569d",
        "producer": {
            "address": "0x22a305607F87f4a3Aab613c4f6b84b9BAa3E9Dc4",
            "vname": "F2Pool_2"
        },
        "size": 232323,
        "gasUsed": 233000,
        "gasLimit": 900000,
        "blockReward": 2000000000000,
        "extradata": "0x6e616e6f706f6f6c2e6f7267"
    }
}
```

------

### 3. 交易相关

#### 获取交易列表

**接口**

GET /v1/txs/

**参数**

- url参数：无
- query参数
  - block：区块号或hash，如果指定该参数，则只返回该区块下的交易
  - account：账户地址，如果指定该参数，则只返回该账户下的交易
  - istoken：是否是代币交易，如果是0，则返回所有交易，是1则仅返回代币交易。
  - offset: 分页起码位置
  - page：分布大小
  - order：基于timestamp字段的排序顺序，取值为desc或asc，默认为desc
  - fields：获取的字段列表，如区块链概览页中的交易列表需要字段为"hash,from,to,value,timestamp"。对于字段中的外键，比方说producer，需在后台做关联查询。
- body参数：无

**返回**

```json
{
    "ok": 1,
    "err": null,
    "data": [{
        "id": 7047657,
        "hash": "0xe36b5b71ae7e9762cd6dd3c9e263866c0f5f5886beff7120d039ab9139b483b2",
        "blockNumber": 2323234,
        "timestamp": 1550811455144,
        "from": {
            "address": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784794",
            "vname": null,
            "isContract": false,
            "isToken": false,
            "tokenType": null,
            "tokenSymbol": null,
            "tokenLogo": null,
            "contractName": null,
        },
        "to": {
            "address": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784794",
            "vname": "VNTChain",
            "isContract": true,
            "isToken": true,
            "tokenType": "erc20",
            "tokenSymbol": "vnt",
            "tokenLogo": "http://www.vntchain.io/vnt.png",
            "contractName": "VNTChain"
        },
        "value": 0,
        "gasLimit": 90000,
        "gasPrice": 180000000000000,
        "gasUsed": 21000,
        "nonce": 2323,
        "index": 2,
        "input": "0x19b685a1b66b4bd6566",
        "isToken": true,
        "tokenTo": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784794",
        "tokenAmount": 1000000
    }, {
        "id": 7047656,
        "hash": "0xe36b5b71ae7e9762cd6dd3c9e263866c0f5f5886beff7120d039ab9139b483b1",
        "blockNumber": 2323233,
        "timestamp": 1550811455142,
        "from": {
            "address": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784794",
            "vname": null,
            "isContract": false,
            "isToken": false,
            "tokenType": null,
            "tokenSymbol": null,
            "tokenLogo": null,
            "contractName": null,
        },
        "to": {
            "address": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784793",
            "vname": null,
            "isContract": false,
            "isToken": false,
            "tokenType": null,
            "tokenSymbol": null,
            "tokenLogo": null,
            "contractName": null,
        },
        "value": 1000000000,
        "gasLimit": 90000,
        "gasPrice": 180000000000000,
        "gasUsed": 21000,
        "nonce": 2323,
        "index": 2,
        "input": "0x19b685a1b66b4bd6566",
        "isToken": false,
        "tokenTo": null,
        "tokenAmount": null
    }]
}
```

------

#### 获取交易总数

**接口**

GET /v1/txs/count

**参数**

- url参数：无
- query参数：无
- body参数：无

返回

```json
{
    "ok": 1,
    "err": null,
    "data": 1000000
}
```

------

#### 获取交易详情

**接口**

GET /v1/tx/:tx_hash

**参数**

- url参数
  - tx_hash：交易哈希
- query参数
  - fields：获取的字段列表。对于字段中的外键，比方说producer，需在后台做关联查询。
- body参数：无

**返回**

```json
{
    "ok": 1,
    "err": null,
    "data": {
        "id": 7047657,
        "hash": "0xe36b5b71ae7e9762cd6dd3c9e263866c0f5f5886beff7120d039ab9139b483b2",
        "blockNumber": 2323234,
        "timestamp": 1550811455144,
        "from": {
            "address": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784794",
            "vname": null,
            "isContract": false,
            "isToken": false,
            "tokenType": null,
            "tokenSymbol": null,
            "tokenLogo": null,
            "contractName": null,
        },
        "to": {
            "address": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784794",
            "vname": "VNTChain",
            "isContract": true,
            "isToken": true,
            "tokenType": "erc20",
            "tokenSymbol": "vnt",
            "tokenLogo": "http://www.vntchain.io/vnt.png",
            "contractName": "VNTChain"
        },
        "value": 0,
        "gasLimit": 90000,
        "gasPrice": 180000000000000,
        "gasUsed": 21000,
        "nonce": 2323,
        "index": 2,
        "input": "0x19b685a1b66b4bd6566",
        "isToken": true,
        "tokenTo": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784794",
        "tokenAmount": null
    }
}
```

------

### 4. 账户相关

#### 获取账户列表

**接口**

GET /v1/accounts

**参数**

- url参数：无
- query参数
  - offset: 分页起码位置
  - page：分布大小
  - isContract：是否是合约账户，0则返回所有账户，1只返回合约账户
  - isToken：是否是代币合约账户，0则以isContract为准，1则只返回代币账户
  - order：基于balance字段的排序顺序，取值为desc或asc，默认为desc
  - fields：获取的字段列表，如账户列表页的交易列表需要字段为"address,vname,balance,txCount"。对于字段中的外键，比方说contractOwner，需在后台做关联查询。
- body参数：无

**返回**

```json
{
    "ok": 1,
    "err": null,
    "data": [{
        "id": 100,
        "address": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784794",
        "vname": "VNTChain",
        "balance": 1000000000,
        "txCount": 2323,
        "isContract": true,
        "contractName": "VNTChain",
        "contractOwner": {
            "address": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784794",
            "vname": "Kitty"
        },
        "code": "#include vntlib.h...",
        "abi": "{}",
        "home": "http://vntchain.io",
        "initTx": "0xe36b5b71ae7e9762cd6dd3c9e263866c0f5f5886beff7120d039ab9139b483b1",
        "isToken": true,
        "tokenType": "erc20",
        "tokenSymbol": "vnt",
        "tokenLogo": "http://www.vntchain.io/vnt.png",
        "tokenAmount": 100000000000000000000000000000000000000000,
        "tokenAcctCount": 2000000,
        "firstBlock": 10,
        "lastBlock": 1000
    }, {
        "id": 101,
        "address": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784794",
        "vname": "VNTChain",
        "balance": 1000000000,
        "txCount": 2323,
        "isContract": false,
        "contractName": null,
        "contractOwner": null,
        "code": null,
        "abi": null,
        "home": null,
        "initTx": null,
        "isToken": false,
        "tokenType": null,
        "tokenSymbol": null,
        "tokenLogo": null,
        "tokenAmount": null,
        "tokenAcctCount": null,
        "firstBlock": 10,
        "lastBlock": 1001
    }]
}
```

------

#### 获取账户总数

**接口**

GET /v1/accounts/count

**参数**

- url参数：无
- query参数：无
- body参数：无

返回

```json
{
    "ok": 1,
    "err": null,
    "data": 1000000
}
```

------

#### 获取账户详情

**接口**

GET /v1/accounts/:address

**参数**

- url参数
  - Address：账户地址
- query参数
  - fields：fields：获取的字段列表，对于字段中的外键，比方说contractOwner，需在后台做关联查询。
- body参数：无

**返回**

```json
{
    "ok": 1,
    "err": null,
    "data": {
        "id": 100,
        "address": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784794",
        "vname": "VNTChain",
        "balance": 1000000000,
        "txCount": 2323,
        "isContract": true,
        "contractName": "VNTChain",
        "contractOwner": {
            "address": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784794",
            "vname": "Kitty"
        },
        "code": "0x2230239090202323490o2342349002340834284",
        "abi": "{}",
        "home": "http://vntchain.io",
        "initTx": "0xe36b5b71ae7e9762cd6dd3c9e263866c0f5f5886beff7120d039ab9139b483b1",
        "isToken": true,
        "tokenType": "erc20",
        "tokenSymbol": "vnt",
        "tokenLogo": "http://www.vntchain.io/vnt.png",
        "tokenAmount": 100000000000000000000000000000000000000000,
        "tokenAcctCount": 2000000,
        "firstBlock": 10,
        "lastBlock": 1000
    }
}
```

------

#### 获取账户代表余额

**接口**

GET /v1/accounts/:address/tokens

**参数**

- url参数
  - Address：账户地址
- query参：无
- body参数：无

**返回**

```json
{
    "ok": 1,
    "err": null,
    "data": [{
        "address": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784794",
        "token": {
            "address": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784794",
            "tokenSymbol": "MAM"
        },
        "price": {
            "usd": "0.00000023",
            "cny": "0.00004",
            "vnt": "0.0001"
        },
        "balance": 2000000000000
    }, {
        "address": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784794",
        "token": {
            "address": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784793",
            "tokenSymbol": "KITTY"
        },
        "price": {
            "usd": "0.00000023",
            "cny": "0.00004",
            "vnt": "0.0001"
        },
        "balance": 2000000000000
    }]
}
```

------

### 5. 代币相关

#### 获取持有人

**接口**

GET /v1/token/:address/holders

**参数**

- url参数：
  - "address": 代币的合约地址
- query参数
  - offset: 分页起码位置
  - page：分布大小
  - order：基于balance字段的排序顺序，取值为desc或asc，默认为desc
- body参数：无

**返回**

```json
{
    "ok": 1,
    "err": null,
    "data": [{
        "address": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784794",
        "balance": 2000000000000
    }, {
        "address": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784794",
        "balance": 2000000000000
    }]
}
```

------



### 6. 超级结点相关

#### 取超级节点列表

**接口**

GET /v1/nodes/

**参数**

- url参数：
  - "address": 代币的合约地址
- query参数
  - offset: 分页起码位置
  - page：分布大小
  - order：基于votes字段的排序顺序，取值为desc或asc，默认为desc
- body参数：无

**返回**

```json
{
    "ok": 1,
    "err": null,
    "data": [{
        "id": 10,
        "address": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784793",
        "vname": "HangZhouYunPhant1",
        "home": "https://vntchain.io",
        "logo": "https://vntchain.io/vnt.png",
        "ip": "172.148.11.2",
        "status": "1",
        "votes": "1000"
    }, {
        "id": 11,
        "address": "0x75771dedde9707fbb78d9f0dbdc8a4d4e7784792",
        "vname": "HangZhouYunPhant2",
        "home": "https://vntchain.io",
        "logo": "https://vntchain.io/vnt.png",
        "ip": "172.148.11.3",
        "status": "0",
        "votes": "1000"
    }]
}
```

------


![设计图](https://github.com/vntchain/vnt-explorer/blob/master/doc/design.png)



### 1. 数据库ORM模块

负责如下功能：

- 数据库连接
- 数据表Model定义与同步
- 通过Model进行数据的读写

------

### 2. 数据爬取模块vGrabber

负责从区块数据中，爬取区块、交易、账户、合约、代币数据，进入数据库中。

该模块须是一个独立的进程，且实时监听区块的更新。

该模块可以嵌入到go-vnt区块同步模块中：给go-vnt增加一个配置项syncmysql, mysql-host, mysqluser, mysql-password, mysql-port等配置，使go-vnt在同步区块数据的同时，同步解析数据到mysql数据库中。

该模块也可以是一个独立的程序，通过rpc连接全节点来同步数据。

------

### 3. 接口模块API

实现[二、接口设计](#二-接口设计)中的接口





## 四、任务表

### 1. 数据库ORM模块

#### 结构体：

- Block
- Transaction
- Account
- TokenBalance
- Node
- Network

#### 数据库接口

##### 网络相关

- Network.List() 获取所有的网络，读取配置文件，或者内存中的数据
- Network.Get(netnumber) 根据网络号获取某个网络的详情

##### 区块相关

- Block.Insert(block) 插入区块数据
- Block.List()获取区块列表，需支持分页，支持动态的字段，支持外键关联查询，支持以number字段进行排序
- Block.Count() 获取区块总数
- Block.Get(hash_or_number) 获取区块详情，支持动态字段，支持外键关联查询

##### 交易相关

- Transaction.Insert(tx)插入交易数据
- Transaction.List(block, account, istoken) 获取交易列表，支持分布，支持通过区块、账户、是否是token等字段的过滤，支持动态字段，支持外键关联查询
- Transaction.Count() 交易总数
- Transaction.Get(txHash) 获取交易详情，支持动态字段，支持外键关联查询

##### 账户相关

- Account.Insert(account) 插入账户

- Account.List()获取账户列表，支持分页，支持通过istoken，isContract等字段进行过滤，支持通过balance字段进行排序，支持动态字段获取
- Account.Get(address) 获取账户详情，支持动态字段，支持外键关联查询
- Account.Count() 获取账户总数

##### 代币相关

- TokenBalance.GetHolders(tokenAddress) 获取代币的持有人列表

##### 超级节点相关

- Node.List() 获取超级节点列表，支持以votes字段进行排序



### 2. 数据同步模块



### 3. 接口模块

#### 网络相关

#### 区块相关

#### 交易相关

#### 账户相关

#### 代币相关

#### 超级节点相关



## 五、时间安排

#### 2月25	数据库结构体定义

杨红星：Blocks，Transactions， Nodes

苑振霞：Accounts，TokenBalances， Networks

闫凤喜：基础环境搭建



#### 2月26号-2月27号	数据库接口开发

杨红星：Blocks，Transactions

苑振霞：Accounts，TokenBalances

闫凤喜：Nodes, Networks

闫凤喜：数据库表dbsync功能：根据结构体，自动生成对应的表格；结构体关联查询功能。



#### 2月28-3月6号	数据同步模块

闫凤喜



#### 2月28-3月6号	http接口开发

杨红星：区块、交易、网络相关

苑振霞：账户，代币、超级节点相关



#### 3月6号-3月10号	联调