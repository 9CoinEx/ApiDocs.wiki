## 接口列表
| 接口数据类型 | 请求方法 | 类型     | 描述  | 需要验签  |
| ------------ | ----- | ------ | ----- | ----- |
| 交易品种信息      | [GET /api/common/getAllSymbol](#获取所有币种交易对)  | GET | 所有币种交易对  | N |
| 市场行情       | [GET /api/getKline](#获取k线数据)  | GET | k线数据  | N |
| 市场行情       | [GET /api/market/quotation](#获取交易行情)  | GET | 全部symbol的交易行情 | N |
| 市场行情       | [GET /api/market/buy-depth](#买盘深度)  | GET | 买盘深度行情（单个symbol） | N |
| 市场行情       | [GET /api/market/sell-depth](#get-markettrade-获取-trade-detail-数据)  | GET | 卖盘深度行情（单个symbol）| N |
| 市场行情       | [GET /api/market/buy_sell-depth](#get-markethistorytrade-批量获取最近的交易记录)  | GET | 买卖盘深度行情（单个symbol） | N |
| 用户订单信息       | [GET /api/order/orders/now](#get-marketdetail-获取-market-detail-24小时成交量数据)  | GET | 当前委托（单个symbol）  |Y |
| 用户订单信息       | [GET /api/order/orders/history](#get-v1commonsymbols-查询pro站支持的所有交易对及精度)  | GET | 历史委托（单个symbol）  |Y |
| 用户订单信息       | [GET /api/order/historyTrade](#get-v1commoncurrencys-查询pro站支持的所有币种)  | GET | 历史成交（单个symbol）  |Y |
| 系统信息       | [GET /api/common/getCurrentTime](#get-v1commontimestamp-查询系统当前时间)  | GET | 查询当前系统时间  |N |
|账户信息	|[GET /api/account/balance](#get-v1accountaccounts)|	GET| 查询用户资产| Y|
|账户信息	|[GET /api/deposit-withdraw/record](#get-v1accountaccountsaccount-idbalance-查询pro站指定账户的余额)|GET|充提币记录(单个symbol)	|Y|
|交易	|[POST /api/order/addOrder](#post-v1orderordersplace-pro站下单)|POST|	挂单	|Y|
|交易	|[POST /api/order/cancelOrder](#post-v1orderordersorder-idsubmitcancel--申请撤销一个订单请求)|POST|	按orderid撤销一个订单	|Y|

## 市场行情
### 获取所有币种交易对

**请求URL：** 
- ` https://xx.com/api/common/getAllSymbol`
  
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
|currencyId |int   |主币种id |
|tradeCurrencyId |int   |基础币种id |
|cyId |int   |交易对id |
|cyMark |String  |主币种名称 |
|currencyMark |String  |交易对名称 |


### 获取k线数据

**请求URL：** 
- ` https://xx.com/api/getKline`
  
**请求方式：**
- GET

**请求参数：**

|参数名|类型|是否必须|描述|默认|取值范围|
|:----    |:-------|:---    |:--- |-- -|------      |
|cyId    |String |true|  |    |    | 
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
- ` https://xx.com/api/market/quotation`
  
**请求方式：**
- GET

**请求参数：**

|参数名|类型|是否必须|描述|默认|取值范围|
|:----    |:-------|:---    |:--- |-- -|------      |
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
- ` https://xx.com/api/market/buy-depth`
  
**请求方式：**
- GET

**请求参数：**

|参数名|类型|是否必须|描述|默认|取值范围|
|:----    |:-------|:---    |:--- |-- -|------      |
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
|:-----  |:-----|-----                           |
|wtlnum |number   |数量 |
|price |number   |价格 |