# API Reference
**文档中涉及到`accessKey`需要在9coin官网申请**

**`symbol` 规则：<br>** 基础币种+计价币种。如`BTC/USDT`

## 接口列表
| 接口数据类型 | 请求方法 | 类型     | 描述  | 需要验签  |
| ------------ | ----- | ------ | ----- | ----- |
| 交易品种信息      | [GET /api/common/getAllSymbol](#获取所有币种交易对)   | GET | 所有币种交易对  | N |
| 市场行情       | [GET /api/getKline](#获取k线数据)   | GET | k线数据  | N |
| 市场行情       | [GET /api/market/quotation](#获取交易行情)   | GET | 全部symbol的交易行情 | N |
| 市场行情       | [GET /api/market/buy-depth](#买盘深度)  | GET | 买盘深度行情（单个symbol） | N |
| 市场行情       | [GET /api/market/sell-depth](#卖盘深度)   | GET | 卖盘深度行情（单个symbol）| N |
| 市场行情       | [GET /api/market/buy_sell-depth](#买卖盘深度)   | GET | 买卖盘深度行情（单个symbol） | N |
| 用户订单信息       | [GET /api/order/orders/now](#获取当前委托)   | GET | 当前委托（单个symbol）  |Y |
| 用户订单信息       | [GET /api/order/orders/history](#获取历史委托)  | GET | 历史委托（单个symbol）  |Y |
| 用户订单信息       | [GET /api/order/historyTrade](#获取历史成交)   | GET | 历史成交（单个symbol）  |Y |
| 系统信息       | [GET /api/common/getCurrentTime](#获取系统当前时间)   | GET | 查询当前系统时间  |N |
|账户信息	|[GET /api/account/balance](#获取个人资产)    |	GET| 查询用户资产| Y|
|账户信息	|[GET /api/deposit-withdraw/record](#充提币记录)  |GET|充提币记录(单个symbol)	|Y|
|交易	|[POST /api/order/addOrder](#挂单)  |POST|	挂单	|Y|
|交易	|[POST /api/order/cancelOrder](#撤销订单)  |POST|	按orderid撤销一个订单	|Y|

## 市场行情
### 获取所有币种交易对

**请求URL：** 
- ` https://api.9coin.pro/api/common/getAllSymbol`
  
**请求方式：**
- GET

**请求参数：**
- 无

 **返回示例**

``` 
  {
    "code": 0,
    "data": [
        {
            "currencyId": 37,
            "currencyMark": "ETH",
            "cyId": 27,
            "cyMark": "ETH_BTC",
            "tradeCurrencyId": 40
        },
        {
            "currencyId": 40,
            "currencyMark": "BTC",
            "cyId": 28,
            "cyMark": "BTC_USDT",
            "tradeCurrencyId": 63
        }
    ],
    "msg": "success"
}
```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|currencyId |int   |基础币种id |
|tradeCurrencyId |int   |计价币种id |
|cyId |int   |交易对id |
|cyMark |String  |主币种名称 |
|currencyMark |String  |交易对名称 |


### 获取k线数据

**请求URL：** 
- ` https://api.9coin.pro/api/getKline`
  
**请求方式：**
- GET

**请求参数：**

|参数名|类型|是否必须|描述|默认|取值范围|
|:----    |:-------|:---    |:--- |---|------      |
|cyId    |String |true|交易对id  |    |    | 
|type |String |true |k线类型   |   |  1 (min),5 (min), 15 (min), 30 (min), 60 (min), 1440 (1day)  |

 **返回示例**

``` 
 {
    "code": 0,
    "data": [
        {
            "volume": 2.59460977,
            "high": 0.03446425,
            "low": 0.03445214,
            "start": 0.03445959,
            "end": 0.0344568,
            "time": 1540858920,
            "cy_id": 27
        },
        {
            "volume": 4.13454634,
            "high": 0.0344654,
            "low": 0.03445212,
            "start": 0.03445684,
            "end": 0.03445959,
            "time": 1540858860,
            "cy_id": 27
        }
    ],
    "msg": "success"
}
```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|volume |String   |成交量 |
|high |String   |最高价 |
|low |String   |最低价 |
|start |String  |开盘价 |
|end |String  |收盘价 |
|time |String  |时间戳 |
|cy_id |String  |交易对名称 |


### 获取交易行情

**请求URL：** 
- ` https://api.9coin.pro/api/market/quotation`
  
**请求方式：**
- GET

**请求参数：**

|参数名|类型|是否必须|描述|默认|取值范围|
|:----    |:-------|:---    |:--- |---|------      |
|currencyGroup    |String |true| 交易市场分组标记 |    |  1(eth),2(usdt),3(btc)  |


 **返回示例**

``` 
 {
    "code": 0,
    "data": [
        {
            "24HChange": "-99.98%",
            "24HDoneVolume": 0,
            "24HHigh": "545461.84493388",
            "newPriceChange": "¥0.203",
            "newPrice": 0.00013677,
            "cyMark": "CHHC/ETH",
            "24HLow": "0.00013599"
        },
        {
            "24HChange": "-99.19%",
            "24HDoneVolume": 0,
            "24HHigh": "0.16655196",
            "newPriceChange": "¥0.085",
            "newPrice": 0.00005736,
            "cyMark": "T9/ETH",
            "24HLow": "-0.00000001"
        }
    ],
    "msg": "success"
}
```

 **返回参数说明** 
 
|参数|类型|描述|
|:-------|:-------|:-------|
| 24HChange | string| 24小时涨跌 |
| 24HDoneVolume | number| 24小时成交量 |
| 24HHigh | string| 24小时最高价 |
| newPriceChange | string| 最新价人民币价格 |
| newPrice | number| 最新价 |
| cyMark | string| 交易对名称 |
| 24HLow | string| 24小时最低价 |


### 买盘深度

**请求URL：** 
- ` https://api.9coin.pro/api/market/buy-depth`
  
**请求方式：**
- GET

**请求参数：**

|参数名|类型|是否必须|描述|默认|取值范围|
|:----    |:-------|:---    |:--- |---|------      |
|cyId    |String |true|交易对id  |    |    | |

 **返回示例**

``` 
 {
    "code": 200,
    "data": [
        {
            "wtlnum": 0.07906856,
            "price": 0.03500101
        },
        {
            "wtlnum": 0.01848266,
            "price": 0.03500037
        },
        {
            "wtlnum": 0.02000161,
            "price": 0.03499867
        }
    ]
}
```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----  |
|wtlnum |number   |数量 |
|price |number   |价格 |


### 卖盘深度

**请求URL：** 
- ` https://api.9coin.pro/api/market/sell-depth`
  
**请求方式：**
- GET

**请求参数：**

|参数名|类型|是否必须|描述|默认|取值范围|
|:----    |:-------|:---    |:--- |---|------      |
|cyId    |String |true| 交易对id |    |    | |

 **返回示例**

``` 
{
    "code": 200,
    "data": [
        {
            "wtlnum": 0.02000815,
            "price": 0.03500623
        },
        {
            "wtlnum": 0.05096953,
            "price": 0.03500699
        },
        {
            "wtlnum": 0.02098041,
            "price": 0.03501265
        }
    ]
}
```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|----- |
|wtlnum |number   |数量 |
|price |number   |价格 |


### 买卖盘深度

**请求URL：** 
- ` https://api.9coin.pro/api/market/buy_sell-depth`
  
**请求方式：**
- GET

**请求参数：**

|参数名|类型|是否必须|描述|默认|取值范围|
|:----    |:-------|:---    |:--- |---|------      |
|cyId    |String |true|  |  交易对id |    | |

 **返回示例**

``` 
 {
    "code": 200,
    "data": {
        "buy": [
            {
                "wtlnum": 0.017552,
                "price": 0.03507407
            },
            {
                "wtlnum": 0.02787722,
                "price": 0.03507344
            }e": 0.03499073
        ],
        "sell": [
            {
                "wtlnum": 0.01803489,
                "price": 0.03497885
            },
            {
                "wtlnum": 0.03096907,
                "price": 0.03498038
            }
        ]
    }
}
```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----|
|wtlnum |number   |数量 |
|price |number   |价格 |


## 用户订单信息
### 获取当前委托

**请求URL：** 
- ` https://api.9coin.pro/api/order/orders/now`
  
**请求方式：**
- GET

**请求参数：**

|参数名|类型|是否必须|描述|默认|取值范围|
|:----    |:-------    |:--- |---|------|------|
|cyId    |String |true|  交易对id|             |    |
|accessKey |String |true |  网页申请的accessKey  |    |   |
|pageNum|String |true| 起始页数  |      |  1 开始 |
|pageSize|String |true| 记录条数 |   | 1 开始 |

 **返回示例**

``` 
{
    "code": 0,
    "data": {
        "startIndex": 0,
        "totalPage": 2,
        "pageSize": 12,
        "end": 11,
        "list": [
            {
                "tradeMoney": 0,
                "ordersId": 4463350,
                "addTime": 1542423156,
                "dealPercent": "0.0000%",
                "price": 7700,
                "num": 0.85222222,
                "tradeNum": 0,
                "type": "sell",
                "cyMark": "BTC/USDT",
                "memberId": 88949,
                "status": false
            },
            {
                "tradeMoney": 0,
                "ordersId": 4463349,
                "addTime": 1542422406,
                "dealPercent": "0.0000%",
                "price": 7700,
                "num": 0.85222222,
                "tradeNum": 0,
                "type": "sell",
                "cyMark": "BTC/USDT",
                "memberId": 88949,
                "status": false
            }
        ],
        "totalRecord": 17,
        "pageNum": 1
    },
    "msg": "success"
}
```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----|
|volume |String   |成交量 |
|high |String   |最高价 |
|low |String   |最低价 |
|start |String  |开盘价 |
|end |String  |收盘价 |
|time |String  |时间戳 |
|cy_id |String  |交易对名称 |


### 获取历史委托

**请求URL：** 
- ` https://api.9coin.pro/api/order/orders/history`
  
**请求方式：**
- GET

**请求参数：**

|参数名|类型|是否必须|描述|默认|取值范围|
|:----    |:-------|:---    |:--- |---|------      |
|accessKey    |String |true| 用户申请的accessKey |    |    | 
|currencyId    |String |true| 基础币种id |    |    | 
|currencyTradeId |String |true |计价币种id  |   |  |
|startDate    |String |true|开始日期  |    | yyyy-MM-dd   |
|endDate    |String |true| 结束日期 |    |  yyyy-MM-dd    | 
|pageNum    |String |true| 起始页数 |    | 1 开始  | 
|pageSize    |String |true| 记录条数 |    |  1开始  | 
|type    |String |true| 交易类型 |    |   buy,sell | 
|status    |String |true| 订单状态 |    |  10(全部),0(未成交), 1(部分成交),2(已成交),-1(撤销)| 

 **返回示例**

``` 
 {
    "code": 0,
    "data": {
        "startIndex": 0,
        "totalPage": 1,
        "pageSize": 12,
        "end": 11,
        "list": [
            {
                "tradeMoney": 0,
                "ordersId": 4463325,
                "addTime": 1540178762,
                "percentPrice": 1,
                "price": 1,
                "num": 11,
                "tradeNum": 0,
                "type": "buy",
                "cyMark": "BTC_USDT",
                "memberId": 88949,
                "status": 0
            }
        ],
        "totalRecord": 8,
        "pageNum": 1
    },
    "msg": "success"
}
```

 **返回参数说明** 
- list参数说明

|参数名|类型|说明|
|:-----  |:-----|-----|
|tradeMoney |String   |成交金额 |
|ordersId |String   |订单id |
|addTime |String   |时间戳 |
|percentPrice |String  |成交均价 |
|price |String  |挂单价格 |
|num |String  |挂单数量|
|tradeNum |String  |成交数量 |
|type |String  |交易类型|
|cyMark |String  |交易对名称 |
|memberId |String  |用户id |
|status |String  |订单状态 |


### 获取历史成交

**请求URL：** 
- ` https://api.9coin.pro/api/order/historyTrade`
  
**请求方式：**
- GET

**请求参数：**

|参数名|类型|是否必须|描述|默认|取值范围|
|:----    |:-------|:---    |:--- |---|------      |
|accessKey    |String |true|  用户申请的accessKey|    |    | 
|pageNum |String |true |开始页数   |   | 1开始|
|pageSize |String |true|记录条数  |    | 1开始   | 
|startDate |String |true |开始日期   |   | yyyy-MM-dd |
|endDate |String |true|结束日期 |    |  yyyy-MM-dd  | 
|currencyId |String |true |基础币种id   |   |  |
|currencyTradeId |String |true|  计价币种id|    |    | |

 **返回示例**

``` 
 {
    "code": 0,
    "data": {
        "startIndex": 0,
        "totalPage": 1,
        "pageSize": 12,
        "end": 11,
        "list": [
            {
                "addTime": 1537412422,
                "fee": 1,
                "num": 1000,
                "type": "buy",
                "tradeMoney": 0.0234,
                "money": 0.0234,
                "percentPrice": 0.0000234,
                "price": 0.0000234,
                "currencyId": 82,
                "currencyTradeId": 37,
                "cyMark": "DANG_ETH",
                "tradeId": 14473647,
                "memberId": 88949
            }

        ],
        "totalRecord": 12,
        "pageNum": 1
    },
    "msg": "success"
}
```

 **返回参数说明** 
- list参数说明

|参数名|类型|说明|
|:-----  |:-----|-----|
| addTime | int| 时间戳 |
| fee | number| 手续费 |
| num | number| 数量 |
| type | string| 类型 |
| tradeMoney | number| 成交金额 |
| money | number| 总金额|
| percentPrice | number| 成交均价 |
| price | number| 价格 |
| currencyId | int| 基础币种id |
| currencyTradeId | int| 计价币种id |
| cyMark | string| 交易对名称 |
| tradeId | int| 交易id |
| memberId | int| 用户id |

## 公共API
### 获取系统当前时间

**请求URL：** 
- ` https://api.9coin.pro/api/common/getCurrentTime`
  
**请求方式：**
- GET

**请求参数：**
- 无

 **返回示例**

``` 
 {
    "code": 0,
    "data": "1542440908226",
    "msg": "success"
}
```

 **返回参数说明** 

系统时间戳


## 账户信息
### 获取个人资产

**请求URL：** 
- ` https://api.9coin.pro/api/account/balance`
  
**请求方式：**
- GET

**请求参数：**

|参数名|类型|是否必须|描述|默认|取值范围|
|:----    |:-------|:---    |:--- |---|------      |
|accessKey    |String |true|  |  用户申请的accessKey  |    | |


 **返回示例**

``` 
 {
    "code": 0,
    "data": [
        {
            "currencyMark": "ETH",
            "forzenNum": 0,
            "num": 10956.39257012
        },
        {
            "currencyMark": "ETC",
            "forzenNum": 0,
            "num": 12489.26072474
        },
        {
            "currencyMark": "BTC",
            "forzenNum": 17.55666753,
            "num": 10016.47181539
        }
    ],
    "msg": "success"
}
```

 **返回参数说明** 

|参数|类型|描述|
|:-------|:-------|:-------|
| currencyMark | string| 币种名称 |
| forzenNum | number| 冻结 |
| num | number| 余额 |


### 充提币记录

**请求URL：** 
- ` https://api.9coin.pro/api/deposit-withdraw/record`
  
**请求方式：**
- GET

**请求参数：**

|参数名|类型|是否必须|描述|默认|取值范围|
|:----    |:-------|:---    |:--- |---|------      |
|accessKey    |String |true| 用户申请的accessKey |    |    | 
|pageNum |String |true |开始页数   |   |  1开始 |
|pageSize    |String |true| 记录条数 |    |  1开始  | 
|currencyId |String |true |币种id   |   |   |  |

 **返回示例**

``` 
{
    "code": 0,
    "data": [
        {
            "addTime": 1539071620,
            "num": "10.00000000",
            "progress": "充值失败",
            "status": 7
        },
        {
            "addTime": 1539055049,
            "num": "123.00000000",
            "progress": "邮件确认中",
            "status": 6
        },
        {
            "addTime": 1539055017,
            "num": "123.00000000",
            "progress": "已撤销",
            "status": 5
        }
    ],
    "msg": "success"
}
```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----|
| addTime | int| 时间戳 |
| num | string| 数量 |
| progress | string| 状态说明 |
| status | int| 状态标记 |


## 交易
### 挂单

**请求URL：** 
- ` https://api.9coin.pro/api/order/addOrder`
  
**请求方式：**
- POST

**请求参数：**

|参数名|类型|是否必须|描述|默认|取值范围|
|:----    |:-------|:---    |:--- |---|------      |
|accessKey    |String |true|用户申请的accesskey  |    |    | 
|price    |String |true|  价格|    |  小数位不超过8位  | 
|num |String |true |数量   |   | 小数位不超过8位 |
|currencyId    |String |true| 基础币种id |    |    | 
|currencyTradeId    |String |true|  计价币种id|    |    | 
|type    |String |true| 交易类型|    |   buy,sell | 

 **返回示例**

``` 
 {
    "code": 0,
    "msg": "挂单成功"
}
```


### 撤销订单

**请求URL：** 
- ` https://api.9coin.pro/api/order/cancelOrder`
  
**请求方式：**
- POST

**请求参数：**

|参数名|类型|是否必须|描述|默认|取值范围|
|:----    |:-------|:---    |:--- |---|------      |
|accessKey    |String |true|用户申请的accessKey|    |    | 
|ordersId |String |true |订单id   |   |  |   |

 **返回示例**
- 成功

``` 
{
    "code": 0,
    "msg": "撤单成功"
}
```
- 失败

```
{
    "code":-1,
    "msg":"订单已撤销"
}
```