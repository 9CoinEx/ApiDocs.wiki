# 安全认证
关于apikey申请和修改，请在“用户中心 - API设置”页面进行相关操作。其中AccessKey为API 访问密钥，SecretKey为用户对请求参数进行加密的密钥（仅申请时可见）。

**重要提示：这两个密钥与账号安全紧密相关，无论何时都请勿向其它人透露。**

## 合法请求结构
基于安全考虑，需要验证身份的请求都必须进行签名运算，请求参数使用Rsa非对称加密算法生成的公钥加密服务端私钥解密，公私钥使用Base64编码。一个合法的请求由以下几部分组成：

* 方法请求地址 即访问服务器地址：api.9coin.pro后面跟上方法名，比如api.9coin.pro/api/order/orders/now。

* API 访问密钥（accessKey） 您申请的 APIKEY 中的accessKey。

* cipherText 公钥加密的参数密文。

* 签名（signature） 用户计算签名的基于哈希的协议，此处使用 HmacSHA256，签名计算得出的值，用于确保签名有效和未被篡改。

例：
```
https://api.9coin.pro/api/order/orders/now?
accessKey=a23xxxxxx99xxxxxx84xxxxxx7xxxx
&cipherText=DxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxCd9xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxzZxxxxxxxxxxxatQ=
&signature=calculated value
```
# 签名运算
API 请求在通过 Internet 发送的过程中极有可能被篡改。为了确保请求未被更改，我们会要求用户在每个请求中带上签名（公共API 除外），来校验参数或参数值在传输途中是否发生了更改。

### 计算签名所需的步骤：

1. 规范要计算签名的请求
因为使用 HmacSHA256 进行签名计算时，使用不同内容计算得到的结果会完全不同。所以在进行签名计算前，请先对请求进行规范化处理。下面以查询当前委托请求为例进行说明

```
https://api.9coin.pro/api/order/orders/now?
accessKey=a23xxxxxx99xxxxxx84xxxxxx7xxxx
&pageSize=12
&pageNum=1
&cyId=28
```

2. 按照**ASCII码的顺序对参数名进行排序。
例如，下面是请求参数的原始顺序，进行过编码后。
```
accessKey=a23xxxxxx99xxxxxx84xxxxxx7xxxx
pageSize=12
pageNum=1
cyId=28
```

这些参数会被排序为：
```
accessKey=a23xxxxxx99xxxxxx84xxxxxx7xxxx
cyId=28
pageNum=1
pageSize=12

```
按照以上顺序，将各参数使用字符’&’连接。
```
accessKey=a23xxxxxx99xxxxxx84xxxxxx7xxxx&cyId=28&pageNum=1&pageSize=12
````
使用 HmacSHA256计算签名。
签名计算得到的字符串：5d5da3104f16ba1340220a0a0eff41c57b395521327619506eea727d57a4768c

将明文参数使用申请apikey时得到的SecretKey进行加密。
进行加密的密钥（SecretKey）
```
MIGxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxtKuPxxxxxxxxxxxxxxx/qxxV+1xx/HIxxU+dbHxxxy9xxxxkXRxxxa9SxxxB
```
加密的数据使用Base64进行编码
```
MoUAZgaT3axW1a3/v4Rm6rPb8+pwsHTBS/CUo0jrKC3b6XgZRYXh/i2HzfIEpxycWLI7LBOo53SHm+D42uG60wspkbtuomuok=
```
将上述值作为参数cipherText的取值添加到 API 请求中。 将此参数添加到请求时，必须将该值进行 URI 编码。

最终，发送到服务器的 API 请求应该为：
```
https://api.9coin.pro/api/order/orders/now?accessKey=a23xxxxxx99xxxxxx84xxxxxx7xxxx&cipherText=aQTIk0sc9uDIZ%2BDsAx7glLqNm6m6Tuk2ldhMOUNKHgUApI7cYDFl6YmuVguOLfjHVeg48peucIYdM81Wciz0iwKgqryT9dshp0/8ZdF8b0Ogmw08V0ac=&signature=9f2ca5d691a0400b45cbf7a7050942c95b2a9021a5817a62e1e526
```