## 接口列表
| 接口数据类型 | 请求方法 | 类型     | 描述  | 需要验签  |
| ------------ | ----- | ------ | ----- | ----- |
| 交易品种信息      | [GET /api/common/getAllSymbol](#get-markethistorykline-)  | GET | 所有币种交易对  | N |
| 市场行情       | [GET /api/getKline](#get-marketdetailmerged-)  | GET | k线数据  | N |
| 市场行情       | [GET /api/market/quotation](#get-markettickers)  | GET | 全部symbol的交易行情 | N |
| 市场行情       | [GET /api/market/buy-depth](#get-marketdepth-获取-market-depth-数据)  | GET | 买盘深度行情（单个symbol） | N |
| 市场行情       | [GET /api/market/sell-depth](#get-markettrade-获取-trade-detail-数据)  | GET | 卖盘深度行情（单个symbol）| N |
| 市场行情       | [GET /api/market/buy_sell-depth](#get-markethistorytrade-批量获取最近的交易记录)  | GET | 买卖盘深度行情（单个symbol） | N |
| 用户订单信息       | [GET /api/order/orders/now](#get-marketdetail-获取-market-detail-24小时成交量数据)  | GET | 当前委托（单个symbol）  |N |
| 用户订单信息       | [GET /api/order/orders/history](#get-v1commonsymbols-查询pro站支持的所有交易对及精度)  | GET | 历史委托（单个symbol）  |N |
| 用户订单信息       | [GET /api/order/historyTrade](#get-v1commoncurrencys-查询pro站支持的所有币种)  | GET | 历史成交（单个symbol）  |N |
| 系统信息       | [GET /api/common/getCurrentTime](#get-v1commontimestamp-查询系统当前时间)  | GET | 查询当前系统时间  |N |
|账户信息	|[GET /api/account/balance](#get-v1accountaccounts)|	GET| 查询用户资产| Y|
|账户信息	|[GET /api/deposit-withdraw/record](#get-v1accountaccountsaccount-idbalance-查询pro站指定账户的余额)|GET|充提币记录(单个symbol)	|Y|
|交易	|[POST /api/order/addOrder](#post-v1orderordersplace-pro站下单)|POST|	挂单	|Y|
|交易	|[POST /api/order/cancelOrder](#post-v1orderordersorder-idsubmitcancel--申请撤销一个订单请求)|POST|	按orderid撤销一个订单	|Y|