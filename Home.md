|请求方法|类型|说明|需要验签|
|:-----  |:-----|-----|-----                           |
|currencyId |int   |主币种id |
|tradeCurrencyId |int   |基础币种id |
|cyId |int   |交易对id |
|cyMark |String  |主币种名称 |
|currencyMark |String  |交易对名称 |
    
**接口描述：** 

- 获取所有币种交易对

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

