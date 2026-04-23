## 分账业务

业务介绍：商户分账主要用于商户将交易成功的资金，按照一定的周期，分账给其他方，可以是合作伙伴、员工、用户或者其他分润方，可余额分帐或单笔订单分帐。

## 查询商户供应商列表

##### 请求URL

-   `{支付域名}/api/mch/supplier/list`

##### 请求方式

-   POST

请求类型：application/json

##### 参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1706842858 | 商户号 |
| 应用ID | appId | 是 | String(24) | 665bc5aebec0848abd6458f0b | 应用ID |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

##### 返回示例

```
{
  <span>"code"</span>: <span>0</span>,
  <span>"data"</span>: {
    <span>"bankList"</span>: <span>"[{<span>\"</span>supplierName<span>\"</span>:<span>\"</span>供应商名称<span>\"</span>,<span>\"</span>supplierCode<span>\"</span>:<span>\"</span>供应商编码<span>\"</span>,<span>\"</span>bankAccountName<span>\"</span>:<span>\"</span>收款账号名称<span>\"</span>,<span>\"</span>bankAccountNumber<span>\"</span>:<span>\"</span>收款账号<span>\"</span>,<span>\"</span>accountNoType<span>\"</span>:2,<span>\"</span>bankCode<span>\"</span>:<span>\"</span>CCB<span>\"</span>,<span>\"</span>supplierId<span>\"</span>:62,<span>\"</span>bankName<span>\"</span>:<span>\"</span>中国建设银行有限公司XXXXX支行<span>\"</span>,<span>\"</span>mchNo<span>\"</span>:<span>\"</span>M170XXXXX126<span>\"</span>}]"</span>
  },
  <span>"msg"</span>: <span>"SUCCESS"</span>,
  <span>"sign"</span>: <span>"1E6DE893BEA0A87C76CF87C116144A22"</span>
}
```

##### 返回参数说明

字段值不为空会返回 完整字段参考添加供应商接口

## 商户新增供应商信息

##### 请求URL

-   `{支付域名}/api/mch/supplier/add`

##### 请求方式

-   POST

请求类型：application/json

##### 参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1706842858 | 商户号 |
| 应用ID | appId | 是 | String(24) | 65bc5aebec0848abd6458f0b | 应用ID |
| 供应商名称 | supplierName | 否 | String(64) | 供应商名称 | 供应商名称 |
| 供应商编码 | supplierCode | 是 | String(64) | XXXXXX | 供应商编码 唯一不可重复 |
| 收款银行卡类型 | accountNoType | 是 | byte(1) | 1 | 银行卡类型: 1-对私, 2-对公 |
| 收款开户银行名称 | bankName | 否 | String(64) | 中国工商银行 | 开户银行名称 |
| 收款开户银行编码 | bankCode | 是 | String(64) | ICBC | 开户银行编码 |
| 收款开户银行账号 | bankAccountNumber | 是 | String(64) | 6217xxxxxxxx | 开户银行账号 |
| 收款开户行账号名称 | bankAccountName | 是 | String(64) | 张三 | 开户行账号名称 |
| 请求时间 | reqTime | 是 | long | 622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

##### 返回示例

```
{
    "<span>code</span>": <span>0</span>,
    <span>"data"</span>: {
        supplierId ：供应商ID
    },
    "msg": <span>"SUCCESS"</span>,
    <span>"sign"</span>: <span>"60959B9C3AE3A3ABC9DA587B1877B18B"</span>
}
```

## 商户修改供应商信息

##### 请求URL

-   `{支付域名}/api/mch/supplier/update`

##### 请求方式

-   POST

请求类型：application/json

##### 参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1706842858 | 商户号 |
| 应用ID | appId | 是 | String(24) | 65bc5aebec0848abd6458f0b | 应用ID |
| 供应商ID | supplierId | 是 | Long(20) | xxxx | 新增供应商时返回ID |
| 供应商名称 | supplierName | 是 | String(64) | 供应商名称 | 供应商名称 |
| 供应商编码 | supplierCode | 是 | String(64) | XXXXXX | 供应商编码 唯一不可重复 |
| 收款银行卡类型 | accountNoType | 是 | byte(1) | 1 | 银行卡类型: 1-对私, 2-对公 |
| 收款开户银行名称 | bankName | 否 | String(64) | 中国工商银行 | 开户银行名称 |
| 收款开户银行编码 | bankCode | 是 | String(64) | ICBC | 开户银行编码 |
| 收款开户银行账号 | bankAccountNumber | 是 | String(64) | 6217xxxxxxxx | 开户银行账号 |
| 收款开户行账号名称 | bankAccountName | 是 | String(64) | 张三 | 开户行账号名称 |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

##### 返回示例

```
{
    <span>"code"</span>: <span>0</span>,
    <span>"msg"</span>: <span>"SUCCESS"</span>,
   <span>"data"</span>: {}
}
```

## 查询商户商品列表

##### 请求URL

-   `{支付域名}/api/mch/product/list`

##### 请求方式

-   POST

请求类型：application/json

##### 参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1706842858 | 商户号 |
| 应用ID | appId | 是 | String(24) | 665bc5aebec0848abd6458f0b | 应用ID |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

##### 返回示例

```
{
  <span>"code"</span>: <span>0</span>,
  <span>"data"</span>: {
    <span>"bankList"</span>: <span>"[{<span>\"</span>productName<span>\"</span>:<span>\"</span>商品名称<span>\"</span>,<span>\"</span>productCode<span>\"</span>:<span>\"</span>商品编码<span>\"</span>,<span>\"</span>productPrice<span>\"</span>:<span>\"</span>商品价格（单位元）<span>\"</span>,<span>\"</span>productId<span>\"</span>:62,<span>\"</span>mchNo<span>\"</span>:<span>\"</span>M170XXXXX126<span>\"</span>}]"</span>
  },
  <span>"msg"</span>: <span>"SUCCESS"</span>,
  <span>"sign"</span>: <span>"1E6DE893BEA0A87C76CF87C116144A22"</span>
}
```

##### 返回参数说明

字段值不为空会返回 完整字段参考添加商品接口

## 商户新增商品信息

##### 请求URL

-   `{支付域名}/api/mch/product/add`

##### 请求方式

-   POST

请求类型：application/json

##### 参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1706842858 | 商户号 |
| 应用ID | appId | 是 | String(24) | 665bc5aebec0848abd6458f0b | 应用ID |
| 商品名称 | productName | 是 | String(64) | 6供应商名称 | 商品名称 |
| 商品编码 | productCode | 是 | String(64) | 6XXXXXX | 商品编码 唯一不可重复 |
| skuid | skuId | 是 | String(256) | 6XXXXXX | skuId 多个用、隔开YE5B000656A1S82160、YE5B000656A1S82165、YE5B000656A1S82170 |
| 商品价格 | productPrice | 是 | String(64) | 61 | 商品价格 单位 元 |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

##### 返回示例

```
{
    "<span>code</span>": <span>0</span>,
    <span>"data"</span>: {
        productId ：商品ID
    },
    "msg": <span>"SUCCESS"</span>,
    <span>"sign"</span>: <span>"60959B9C3AE3A3ABC9DA587B1877B18B"</span>
}
```

## 商户修改商品信息

##### 请求URL

-   `{支付域名}/api/mch/product/update`

##### 请求方式

-   POST

请求类型：application/json

##### 参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1706842858 | 商户号 |
| 应用ID | appId | 是 | String(24) | 665bc5aebec0848abd6458f0b | 应用ID |
| 商品ID | productId | 是 | Long(20) | 6xxxx | 新增商品时返回ID |
| 商品名称 | productName | 是 | String(64) | 6商品名称 | 商品名称 |
| 商品编码 | productCode | 是 | String(64) | 6XXXXXX | 商品编码 唯一不可重复 |
| 商品价格 | productPrice | 是 | String(64) | 61 | 商品价格 单位 元 |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

##### 返回示例

```
{
    <span>"code"</span>: <span>0</span>,
    <span>"msg"</span>: <span>"SUCCESS"</span>,
   <span>"data"</span>: {}
}
```

## 商户商品绑定供应商

##### 请求URL

-   `{支付域名}/api/mch/product/bindSupplier`

##### 请求方式

-   POST

请求类型：application/json

##### 参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1706842858 | 商户号 |
| 应用ID | appId | 是 | String(24) | 665bc5aebec0848abd6458f0b | 应用ID |
| 商品ID | relationId | 否 | Long(20) | 6xxxx | 商品绑定供应商时返回ID（ID不为空时修改绑定信息） |
| 商品ID | productId | 是 | Long(20) | 6xxxx | 新增商品时返回ID |
| 供应商ID | supplierId | 是 | String(64) | 6供应商ID | 供应商ID |
| 分成比例 | shareRatio | 是 | String(64) | 60.2=百分之20 | 供应商对商品分成比例 |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

##### 返回示例

```
{
    <span>"code"</span>: <span>0</span>,
    <span>"msg"</span>: <span>"SUCCESS"</span>,
   <span>"data"</span>: {}
}
```

## 发起商品订单分账

一次分账请求中，有任意一个分账接收方分账失败，则这次分账请求的全部分账明细处理均会失败。

注意：需要在订单支付完成后（建议1分钟后）调用分账接口。

接口说明

适用对象：普通商户 特约商户

请求URL：{支付域名}/api/divisionProductSuppliers/exec

请求方式：POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1621873433953 | 商户号 |
| 应用ID | appId | 是 | String(24) | 60cc09bce4b0f1c0b83761c9 | 应用ID |
| 分账请求号 | divideRequestId | 是 | String(30) | D20160427210604000490 | 商户发起请求生成唯一请求ID |
| 支付订单号 | payOrderId | 是 | String(30) | P20160427210604000490 | 支付中心生成的支付订单号 |
| 分账类型 | divisionType | 是 | int | 1 | 是否使用系统配置的自动分账组： 1-按商品ID 分账 2-按供应商信息分账 |
| 分账商品信息 | receivers | 是 | String(512) | \[\] | 分账商品列表（JSONArray 转换为字符串类型） 参考： \[{ productCode: 商品编码,quantity:1(商品数量),supplierCode:供应商编码,shareRatio:”分账比例(0.2=百分之20)”}\] 当只传入商品编码+数量时 则对绑定该商户的所有供应商进行分账，当传入指定供应商及比例时 按传入参数进行分账 |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 | . |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

请求示例数据

{  
‘version’: ‘1.0’,  
‘reqTime’: ‘1622016572190’,  
‘signType’: ‘MD5’,  
‘sign’: ‘1’,  
‘mchNo’: ‘M1623997351’,  
‘appId’: ‘60cc3ba74ee0e6685f57eb1e’,  
‘payOrderId’: ‘P202108271011463510002’,  
‘receivers’: ‘\[  
{  
“productCode”: “P001”, // 商品编码  
“quantity”: 1, // 商品数量  
“supplierCode”: “S001”, // 供应商编码  
“shareRatio”: “0.5”, // 分账比例 (0.5 = 50%)  
“productPrice”: 20000, // ✅ （单位：分，200.00元 = 20000分）  
“wholesaleAmount”: 20000, // ✅ 吊牌额（单位：分，200.00元 = 20000分）  
“retailAmount”: 18000 // ✅ 零售价（单位：分，180.00元 = 18000分）  
},  
{  
“productCode”: “P002”,  
“quantity”: 1,  
“supplierCode”: “S002”,  
“shareRatio”: “0.3”,  
“productPrice”: 20000,  
“wholesaleAmount”: 35000,  
“retailAmount”: 22000  
}  
\]’  
}

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 返回状态 | code | 是 | int | 0 | 0-处理成功，其他-处理有误，详见错误码 |
| 返回信息 | msg | 否 | String(128) | 签名失败 | 具体错误原因，例如：签名失败、参数格式校验错误 |
| 签名信息 | sign | 否 | String(32) | CCD9083A6DAD9A2DA9F668C3D4517A84 | 对data内数据签名,如data为空则不返回 |
| 返回数据 | data | 否 | String(512) | {} | 返回下单数据,json格式数据 |

data数据格式

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 分账状态 | state | 是 | int | 2 | 分账状态 1-分账成功, 2-分账失败 |
| 上游分账批次号 | channelBatchOrderId | 否 | String(30) | T20160427210604000490 | 上游分账批次号 |
| 渠道错误码 | errCode | 否 | String | 1002 | 渠道返回错误码 |
| 渠道错误描述 | errMsg | 否 | String | ERROR | 渠道返回错误描述 |

返回示例数据

{  
“code”: 0,  
“data”: {  
“errCode”: “unknown-sub-code”,  
“errMsg”: “Business Failed【未知的错误码ACQ.ROYALTY\_ACCOUNT\_NOT\_EXIST】”,  
“state”: 2  
},  
“msg”: “SUCCESS”,  
“sign”: “56836E18015DD7E4FAFE45380C0AD098”  
}

## 发起商品订单供应商分账退回

一次分账退回请求中，有任意一个供应商退回失败，则这次分账退回请求的全部分账明细处理均会失败。

注意：如用户发起退款 订单可退金额小于退款金额 则需要先进行供应商分账退回。

接口说明

适用对象：普通商户 特约商户

请求URL：{支付域名}/api/divisionRefund/exec

请求方式：POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1621873433953 | 商户号 |
| 应用ID | appId | 是 | String(24) | 60cc09bce4b0f1c0b83761c9 | 应用ID |
| 分账退回请求号 | divideRequestId | 是 | String(30) | D20160427210604000490 | 商户发起请求生成唯一请求ID |
| 支付订单号 | payOrderId | 否 | String(30) | P20160427210604000490 | 支付中心生成的支付订单号 |
| 分账退回信息 | receivers | 否 | String(512) | \[\] | 分账退回信息列表（JSONArray 转换为字符串类型） 参考： \[{ productCode:商品编码,supplierCode:供应商编码}\] 如需要全部供应商分账退回 只需传入商品编码 退回指定商品、供应商分账 则需传入商品编码+供应商编码 |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

请求示例数据

{  
‘version’: ‘1.0’,  
‘reqTime’: ‘1622016572190’,  
‘signType’: ‘MD5’,  
‘sign’: ‘1’,  
‘mchNo’: ‘M1623997351’,  
‘appId’: ‘60cc3ba74ee0e6685f57eb1e’,  
‘payOrderId’: ‘P202108271011463510002’,  
‘receivers’: ‘\[{“productId”:800001,”supplierId”:15451515},{“productId”:800002,”supplierId”:16151515}\]’  
}

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 返回状态 | code | 是 | int | 0 | 0-处理成功，其他-处理有误，详见错误码 |
| 返回信息 | msg | 否 | String(128) | 签名失败 | 具体错误原因，例如：签名失败、参数格式校验错误 |
| 签名信息 | sign | 否 | String(32) | CCD9083A6DAD9A2DA9F668C3D4517A84 | 对data内数据签名,如data为空则不返回 |
| 返回数据 | data | 否 | String(512) | {} | 返回下单数据,json格式数据 |

data数据格式

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 分账状态 | state | 是 | int | 2 | 分账状态 1-退回成功, 2-退回失败 |
| 渠道错误码 | errCode | 否 | String | 1002 | 渠道返回错误码 |
| 渠道错误描述 | errMsg | 否 | String | ERROR | 渠道返回错误描述 |

返回示例数据

{  
“code”: 0,  
“data”: {  
“errCode”: “unknown-sub-code”,  
“errMsg”: “Business Failed【未知的错误码ACQ.ROYALTY\_ACCOUNT\_NOT\_EXIST】”,  
“state”: 2  
},  
“msg”: “SUCCESS”,  
“sign”: “56836E18015DD7E4FAFE45380C0AD098”  
}

## 以下是单笔订单分帐

仅支付微信和支付宝官方

微信分账：[https://pay.weixin.qq.com/wiki/doc/api/allocation.php?chapter=26\_1](https://pay.weixin.qq.com/wiki/doc/api/allocation.php?chapter=26\_1)  
支付宝分账： [https://opendocs.alipay.com/open/20190308105425129272/intro](https://opendocs.alipay.com/open/20190308105425129272/intro)

接口目录：

## 绑定分账用户

接口说明

适用对象：普通商户 特约商户

请求URL：{支付域名}/api/division/receiver/bind

请求方式：POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1621873433953 | 商户号 |
| 应用ID | appId | 是 | String(24) | 60cc09bce4b0f1c0b83761c9 | 应用ID |
| 接口代码 | ifCode | 是 | String(10) | wxpay | wxpay-微信官方接口 ; alipay-支付宝官方接口；yeeh5pay-易宝支付 |
| 接收者账号别名 | receiverAlias | 是 | String(64) | 张三 | 接收者账号别名 |
| 组ID | receiverGroupId | 是 | long | 10001 | 需先登录商户系统查找待加入的组ID |
| 分账接收账号类型 | accType | 是 | int | 1 | 分账接收账号类型: 0-个人(对私) 1-商户(对公) |
| 分账接收账号 | accNo | 是 | String(10) | [1231312@qq.com](mailto:1231312@qq.com) | 分账接收账号, 微信个人是openid, 支付宝可以是userId或登录名 |
| 分账接收账号名称 | accName | 否 | String(30) | 张三 | 微信选填（当填入则验证），支付宝账号必填 |
| 分账关系类型 | relationType | 是 | String(30) | wxpay | 分账关系类型： SERVICE\_PROVIDER：服务商 STORE：门店 STAFF：员工 STORE\_OWNER：店主 PARTNER：合作伙伴 HEADQUARTER：总部 BRAND：品牌方 DISTRIBUTOR：分销商 USER：用户 SUPPLIER：供应商 CUSTOM：自定义 |
| 分账关系类型名称 | relationTypeName | 否 | String(30) | wxpay | 当relationType=CUSTOM 必填 |
| 渠道特殊信息 | channelExtInfo | 否 | String(256) | wxpay | 渠道特殊信息 |
| 默认分账比例 | divisionProfit | 是 | String(10) | wxpay | 若分账30% 则填入 0.3 |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

请求示例数据

{  
‘version’: ‘1.0’,  
‘reqTime’: ‘1622016572190’,  
‘signType’: ‘MD5’,  
‘sign’: ‘MD5MD5MD5MD5MD5MD5MD5MD5MD5MD5MD5MD5’,  
‘mchNo’: ‘M1623997000’,  
‘appId’: ‘60cc3ba74ee0e6685f57e000’,  
‘ifCode’: ‘wxpay’,  
‘receiverAlias’: ‘我的第一个账号’,  
‘receiverGroupId’: ‘100001’,  
‘accType’: ‘0’,  
‘accNo’: ‘sfsfsd@qq.com’,  
‘accName’: ‘张三’,  
‘relationType’: ‘OTHERS’,  
‘relationTypeName’: ‘我的员工’,  
‘divisionProfit’: ‘0.3’  
}

返回参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 返回状态 | code | 是 | int | 0 | 0-处理成功，其他-处理有误，详见错误码 |
| 返回信息 | msg | 否 | String(128) | 签名失败 | 具体错误原因，例如：签名失败、参数格式校验错误 |
| 签名信息 | sign | 否 | String(32) | CCD9083A6DAD9A2DA9F668C3D4517A84 | 对data内数据签名,如data为空则不返回 |
| 返回数据 | data | 否 | String(512) | {} | 返回下单数据,json格式数据 |

data数据格式

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 绑定账号ID | receiverId | 是 | long | 10001 | 绑定账号ID, 订单分账将使用该ID |
| 接收者账号别名 | receiverAlias | 是 | String(64) | 张三 | 接收者账号别名 |
| 组ID | receiverGroupId | 是 | long | 10001 | 组ID |
| 分账接收账号类型 | accType | 是 | int | 1 | 分账接收账号类型: 0-个人(对私) 1-商户(对公) |
| 分账接收账号 | accNo | 是 | String(10) | [1231312@qq.com](mailto:1231312@qq.com) | 分账接收账号 |
| 分账接收账号名称 | accName | 否 | String(30) | 张三 | 分账接收账号名称 |
| 分账关系类型 | relationType | 是 | String(30) | wxpay | 分账关系类型 |
| 渠道特殊信息 | channelExtInfo | 否 | String(256) | wxpay | 渠道特殊信息 |
| 默认分账比例 | divisionProfit | 是 | String(10) | wxpay | 默认分账比例 |
| 绑定成功时间 | bindSuccessTime | 是 | Long | 1622016572190 | 绑定成功时间 |
| 绑定状态 | bindState | 是 | int | 1 | 绑定状态 1-绑定成功, 0-绑定异常 |
| 渠道错误码 | errCode | 否 | String | ACQ.PAYMENT\_AUTH\_CODE\_INVALID | 上游渠道返回的错误码 |
| 渠道错误描述 | errMsg | 否 | String | Business Failed 失败 | 上游渠道返回的错误描述 |

返回示例数据

{  
“code”: 0,  
“data”: {  
“accName”: “张三”,  
“accNo”: “sfsfsd@qq.com”,  
“accType”: 0,  
“appId”: “60cc3ba74ee0e6685f57eb1e”,  
“bindState”: 0,  
“divisionProfit”: 0.3,  
“errCode”: “NOAUTH”,  
“errMsg”: “无分账权限”,  
“ifCode”: “wxpay”,  
“mchNo”: “M1623997351”,  
“receiverAlias”: “我的第一个账号”,  
“receiverGroupId”: 100001,  
“relationType”: “OTHERS”,  
“relationTypeName”: “我的员工”  
},  
“msg”: “SUCCESS”,  
“sign”: “552CB91FA1E1DB378A534B377E4E9403”  
}

## 发起订单分账

当订单下单时传入的分账模式 divisionMode = 2商户手动分账(解冻商户金额)，支持商户手动发起订单分账。  
注意：需要在订单支付完成后（建议1分钟后）调用分账接口。

接口说明

适用对象：普通商户 特约商户

请求URL：{支付域名}/api/division/exec

请求方式：POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1621873433953 | 商户号 |
| 应用ID | appId | 是 | String(24) | 60cc09bce4b0f1c0b83761c9 | 应用ID |
| 支付订单号 | payOrderId | 否 | String(30) | P20160427210604000490 | 支付中心生成的支付订单号，与mchOrderNo二者传一即可 |
| 商户单号 | mchOrderNo | 否 | String(30) | 20160427210604000490 | 商户生成的支付单号，与payOrderId二者传一即可 |
| 是否使用系统配置的自动分账组 | useSysAutoDivisionReceivers | 是 | int | 1 | 是否使用系统配置的自动分账组： 0-否 1-是 |
| 分账接收者账号列表 | receivers | 否 | String(512) | \[\] | 接收者账号列表（JSONArray 转换为字符串类型） 仅当useSysAutoDivisionReceivers=0 时该字段值有效。 参考： 方式1： 按账号纬度 \[{ receiverId: 800001, divisionProfit: 0.1 (若不填入则使用系统默认配置值) }\] 方式2： 按组纬度 \[{ receiverGroupId: 100001, (该组所有 当前订单的渠道账号并且可用状态的全部参与分账) divisionProfit: 0.1 (每个账号的分账比例， 若不填入则使用系统默认配置值， 建议不填写) }\] |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

请求示例数据

{  
‘version’: ‘1.0’,  
‘reqTime’: ‘1622016572190’,  
‘signType’: ‘MD5’,  
‘sign’: ‘1’,  
‘mchNo’: ‘M1623997351’,  
‘appId’: ‘60cc3ba74ee0e6685f57eb1e’,  
‘payOrderId’: ‘P202108271011463510002’,  
‘useSysAutoDivisionReceivers’: ‘0’,  
‘receivers’: ‘\[{“receiverGroupId”:””,”receiverId”:”800029”,”divisionProfit”:”0.0001”},{“receiverGroupId”:””,”receiverId”:”800028”,”divisionProfit”:”0.0002”}\]’  
}

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 返回状态 | code | 是 | int | 0 | 0-处理成功，其他-处理有误，详见错误码 |
| 返回信息 | msg | 否 | String(128) | 签名失败 | 具体错误原因，例如：签名失败、参数格式校验错误 |
| 签名信息 | sign | 否 | String(32) | CCD9083A6DAD9A2DA9F668C3D4517A84 | 对data内数据签名,如data为空则不返回 |
| 返回数据 | data | 否 | String(512) | {} | 返回下单数据,json格式数据 |

data数据格式

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 分账状态 | state | 是 | int | 2 | 分账状态 1-分账成功, 2-分账失败 |
| 上游分账批次号 | channelBatchOrderId | 否 | String(30) | T20160427210604000490 | 上游分账批次号 |
| 渠道错误码 | errCode | 否 | String | 1002 | 渠道返回错误码 |
| 渠道错误描述 | errMsg | 否 | String | ERROR | 渠道返回错误描述 |

返回示例数据

{  
“code”: 0,  
“data”: {  
“errCode”: “unknown-sub-code”,  
“errMsg”: “Business Failed【未知的错误码ACQ.ROYALTY\_ACCOUNT\_NOT\_EXIST】”,  
“state”: 2  
},  
“msg”: “SUCCESS”,  
“sign”: “56836E18015DD7E4FAFE45380C0AD098”  
}