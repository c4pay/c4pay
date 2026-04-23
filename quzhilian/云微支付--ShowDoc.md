## 签约

商户可通过此接口，为用户提供从微信小程序上跳转云闪付微信小程序进行签约的能力，签约是后续支付的前置条件。

接口说明

适用对象：普通商户 特约商户

请求URL：{支付域名}/api/aggpay/sign

请求方式：POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1621873433953 | 商户号 |
| 应用ID | appId | 是 | String(24) | 0cc09bce4b0f1c0b83761c9 | 应用ID |
| 易宝商户号 | merchantNo | 是 | String(64) | 1008910001 | 易宝分配商户号 |
| 支付方式 | payWay | 是 | String(30) | UNCONSCIOUS\_PAY | UNCONSCIOUS\_PAY:云微无感支付 |
| 渠道类型 | channel | 是 | String(30) | UNIONPAY | UNIONPAY:云闪付 WECHAT:微信 |
| 签约来源 | signSource | 是 | String(255) | WECHAT\_MINI\_PROGRAM | WECHAT\_MINI\_PROGRAM:微信小程序、WECHAT\_OFFIACCOUNT:微信公众号 |
| 微信公众号ID/微信小程序ID | wxAppId | 是 | String(3) |  | 微信公众号ID/微信小程序ID 微信代扣:商户微信公众号ID 云微小程序:商户小程序ID，用于签约完成功/失败/取消后跳转 |
| 协议ID | agreementId | 是 | String(64) |  | 协议ID商户自己生成的协议号，要求商户保证唯一 |
| 异步通知地址 | notifyUrl | 是 | String(128) | [https://www.abc.com/notify.htm](https://www.abc.com/notify.htm) | 通知地址 签约结果将发送到此地址 |
| 商户小程序path | returnInfo | 否 | String(32) |  | 云微无感支付签约时，商户小程序path，用于签约完成/失败/取消后跳转 |
| 签约订单有效期 | expireTime | 否 | String(256) |  | 签约订单有效期格式”yyyy-MM-dd HH:mm:ss” 不传默认1小时 |
| 发起场景 | invokeScene | 是 | String(32) |  | WECHAT\_OFFIACCOUNT:微信公众号、WECHAT\_MINI\_PROGRAM:微信小程序 |
| 接口版本 | version | 是 | String(3) | 11.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

请求示例数据

{  
“amount”: 8,  
“merchantNo”: “”,  
“mchOrderNo”: “mho1624005107281”,  
“channel”: “UNIONPAY”,  
“payWay”: “UNCONSCIOUS\_PAY”,  
“sign”: “自行生成”,  
“signSource”: “WECHAT\_MINI\_PROGRAM”,  
“wxAppId”: “”,  
“version”: “1.0”,  
“appId”: “60cc09bce4b0f1c0b83761c9”,  
“agreementId”: “自行生成”,  
“notifyUrl”: “[https://www.abc.com](https://www.abc.com/)“,  
“signType”: “MD5”,  
“returnInfo”: “”,  
“invokeScene”: “”,  
“expireTime”: “2024-05-01 10:00:00  
“mchNo”: “M1623984572”,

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
| 易宝唯一协议号 | uniqueAgreementNo | 否 | String(64 | U12021022311124442600 | 易宝唯一协议号 |
| 跳转签约信息 | redirectParam | 否 | String(256） 2 | 跳转签约信息 |
| 渠道错误码 | errCode | 否 | String | ACQ.PAYMENT\_AUTH\_CODE\_INVALID | 上游渠道返回的错误码 |
| 渠道错误描述 | errMsg | 否 | String | Business Failed 失败 | 上游渠道返回的错误描述 |

返回示例数据

{  
“code”: 0,  
“data”: {  
“errCode”: “”,  
“errMsg”: “Business Failed”,  
“uniqueAgreementNo”: “mho1624005752661”,  
“redirectParam”: “P202106181642329900002”  
},  
“msg”: “SUCCESS”,  
“sign”: “F4DA202C516D1F33A12F1E547C5004FD”  
}

## 查询签约

商户可查询签约协议号状态

接口说明

适用对象：普通商户 特约商户

请求URL：{支付域名}/api/aggpay/querySign

请求方式：POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1621873433953 | 商户号 |
| 应用ID | appId | 是 | String(24) | 60cc09bce4b0f1c0b83761c9 | 应用ID |
| 易宝商户号 | merchantNo | 是 | String(30) | 1008910001 | 易宝商户号 |
| 协议ID | agreementId | 是 | String(30) | 0160427210604000490 | 商户生成的协议ID |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

请求示例数据

{  
“merchantNo”: “1008910001”,  
“appId”: “60cc09bce4b0f1c0b83761c9”,  
“sign”: “46940C58B2F3AE426B77A297ABF4D31E”,  
“signType”: “MD5”,  
“agreementId”: “0160427210604000490”,  
“mchNo”: “M1623984572”,  
“version”: “1.0”  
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
| 商户号 | mchNo | 是 | String(30) | M1621873433953 | 商户号 |
| 应用ID | appId | 是 | String(24) | 60cc09bce4b0f1c0b83761c9 | 应用ID |
| 支付方式 | payWay | 是 | String(30) | UNCONSCIOUS\_PAY | AUTH\_PAY:微信签约代扣 UNCONSCIOUS\_PAY:云微无感支付 |
| 渠道类型 | channel | 是 | String(30) | UNIONPAY | WECHAT:微信 UNIONPAY:云闪付 |
| 签约来源 | signSource | 是 | String(30) | WECHAT\_MINI\_PROGRAM | WECHAT\_OFFIACCOUNT:微信公众号,WECHAT\_MINI\_PROGRAM:微信小程序 |
| 微信小程序/公众号appId | wxAppId | 是 | String(30) |  | 微信公众号ID/微信小程序ID |
| 协议模版ID | plainId | 是 | String(32) |  | 协议模版ID |
| 协议ID | agreementId | 是 | String(64) |  | 商户自己生成的协议ID |
| 签约状态 | signStatus | 是 | String(256) |  | INIT:初始化 SIGNED:已签约 UNSIGNED:已解约 |
| 唯一签约协议号 | uniqueAgreementNo | 是 | String |  | 易宝唯一签约协议号 |

返回示例数据

{  
“code”: 0,  
“data”: {  
“payWay”: “UNCONSCIOUS\_PAY”,  
“appId”: “60cc09bce4b0f1c0b83761c9”,  
“channel”: “UNIONPAY”,  
“signSource”: “WECHAT\_MINI\_PROGRAM”,  
“wxAppId”: “”,  
“plainId”: “”,  
“agreementId”: “”,  
“signStatus”: “”,  
“uniqueAgreementNo”: “alipay”,  
“mchNo”: “M1623984572”,  
},  
“msg”: “SUCCESS”,  
“sign”: “9548145EA12D0CD8C1628BCF44E19E0D”  
}

## 解约

用户签约后，用户可以通过商户侧发起解约，解除签约关系。

接口说明

请求URL：{支付域名}/api/aggpay/unsign

请求方式：POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1621873433953 | 商户号 |
| 应用ID | appId | 是 | String(24) | 60cc09bce4b0f1c0b83761c9 | 应用ID |
| 易宝商户号 | merchantNo | 是 | String(30) | 100891001 | 易宝分配的商户号 |
| 协议模版ID | agreementId | 是 | String(30) |  | 协议模版ID |
| 解约备注 | unSignRemark | 否 | long |  | 解约备注 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

请求示例数据

{  
“merchantNo”: “”,  
“appId”: “60cc09bce4b0f1c0b83761c9”,  
“sign”: “46940C58B2F3AE426B77A297ABF4D31E”,  
“signType”: “MD5”,  
“agreementId”: “”,  
“unSignRemark”: “”,  
“mchNo”: “M1623984572”,  
“version”: “1.0”  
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
| 渠道错误码 | errCode | 否 | String | 1002 | 渠道关单返回错误码 |
| 渠道错误描述 | errMsg | 否 | String | 关闭异常 | 渠道关单返回错误描述 |

返回示例数据

{  
“code”: 0,  
“data”: {  
“errCode”: ‘’,  
“errMsg”: ‘’  
},  
“msg”: “SUCCESS”,  
“sign”: “9548145EA12D0CD8C1628BCF44E19E0D”  
}

## 签约/解约结果通知

签约状态变更结果通知。

接口说明

请求URL：该通知地址是通过向平台进行报备配置

请求方式：POST

请求类型：application/x-www-form-urlencoded

通知参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1621873433953 | 商户号 |
| 应用ID | appId | 是 | String(24) | 60cc09bce4b0f1c0b83761c9 | 应用ID |
| 易宝商户号 | merchantNo | 是 | String(30) | 1008910001 | 易宝商户号 |
| 支付方式 | payWay | 是 | String(30) | UNCONSCIOUS\_PAY | AUTH\_PAY:微信签约代扣 UNCONSCIOUS\_PAY:云微无感支付 |
| 渠道类型 | channel | 是 | String(30) | UNIONPAY | WECHAT:微信 UNIONPAY:云闪付 |
| 签约来源 | signSource | 是 | String(30) | WECHAT\_MINI\_PROGRAM | WECHAT\_OFFIACCOUNT:微信公众号,WECHAT\_MINI\_PROGRAM:微信小程序 |
| 微信小程序/公众号appId | wxAppId | 是 | String(30) |  | 微信公众号ID/微信小程序ID |
| 协议模版ID | plainId | 是 | String(32) |  | 协议模版ID |
| 协议ID | agreementId | 是 | String(64) |  | 商户自己生成的协议ID |
| 签约状态 | signStatus | 是 | String(256) |  | INIT:初始化 SIGNED:已签约 UNSIGNED:已解约 |
| 唯一签约协议号 | uniqueAgreementNo | 是 | String |  | 易宝唯一签约协议号 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |

\> 返回结果  
收到回调通知需回写大写“SUCCESS”，如没有回写则最多通知 9次，（通知频率为0/30/60/90/120/150,单位：秒），6次后没有拿到回写则停止通知  
接入结果通知的同时，请务必接入查单接口。当一笔订单没有收到结果通知时，若通知超时时间已超过您的系统容忍量，您可以主动调用查单接口查询订单状态。

通知示例数据

{  
“merchantNo”: “1000891001”,  
“payWay”: “UNCONSCIOUS\_PAY”,  
“channel”: “UNIONPAY”,  
“signSource”: “WECHAT\_MINI\_PROGRAM”,  
“wxAppId”: “”,  
“plainId”: “”,  
“mchNo”: “M1621873433953”,  
“appId”: “60cc09bce4b0f1c0b83761c9”,  
“agreementId”: “”,  
“signStatus”: “SIGNED”,  
“uniqueAgreementNo”: “”,  
“sign”: “C380BEC2BFD727A4B6845133519F3AD6”  
}