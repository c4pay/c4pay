##### 简要描述

-   附件上传接口 调用个人开户之前先调用此接口上传身份证正反面,仅用于苏宁银行直连产品

##### 请求URL

-   `{支付域名}/api/file/upload`

##### 请求方式

-   POST

请求类型：application/json

##### 参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1706842858 | 商户号 |
| 应用ID | appId | 是 | String(24) | 665bc5aebec0848abd6458f0b | 应用ID |
| 附件 | merQual | 是 | MultipartFile | 665bc5aebec0848abd6458f0b | 附件 |

##### 返回示例

```
{
    <span>"code"</span>: <span>0</span>,
    <span>"data"</span>: {
            <span>"merQualUrl"</span>: <span>"附件链接"</span>,
    },
    <span>"msg"</span>: <span>"SUCCESS"</span>,
    <span>"sign"</span>: <span>"60959B9C3AE3A3ABC9DA587B1877B18B"</span>
}
```

##### 返回参数说明

##### 备注

-   更多返回错误代码请看首页的错误代码描述

## 个人四要素开户

商户可通过此接口 进行苏宁银行个人账户开户。

接口说明

适用对象：普通商户 特约商户

请求URL：{支付域名}/api/snb/openAcc

请求方式：POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1621873433953 | 商户号 |
| 应用ID | appId | 是 | String(24) | 0cc09bce4b0f1c0b83761c9 | 应用ID |
| 请求流水号 | channelSerialNo | 是 | String(24) |  | 商户自己生成的24位流水号 唯一不可重复 |
| 开户人名称 | customerName | 是 | String(30) |  |  |
| 证件类型 | idType | 是 | String(30) | 10 | 10-身份证 |
| 证件号码 | idNo | 是 | String(32) |  |  |
| 身份证正面url | idUrlFront | 是 | String(200) |  |  |
| 身份证反面url | idUrlBack | 是 | String(200) |  |  |
| 职业代码 | profession | 是 | String(64) |  | 职业代码字典请联系客服 |
| 手机号 | phone | 是 | String(32) |  |  |
| 绑定卡银行卡号 | relCardNbr | 是 | String(32) |  |  |
| 绑定卡银行账户名 | relCardName | 是 | String(32) |  |  |
| 绑定卡开户行行号 | relCardBankNo | 是 | String(32) |  |  |
| 绑定卡开户行行名 | relCardBankName | 是 | String(32) |  |  |
| 接口版本 | version | 是 | String(3) | 11.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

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
| 账号 | acctNbr | 否 | String(64） |  |  |
| 账户名称 | acctName | 否 | String(256） |  |  |
| 开户日期 | acctNbr | 否 | String(64 |  |  |
| 开户行名称 | bankName | 否 | String(256） |  |  |

返回示例数据

{  
“code”: 0,  
“data”: {  
“acctNbr”: “”,  
“acctName”: “”,  
“acctDate”: “”,  
“bankName”: “”  
},  
“msg”: “SUCCESS”,  
“sign”: “F4DA202C516D1F33A12F1E547C5004FD”  
}

## 个人四要素开户结果查询

商户可通过此接口 进行苏宁银行个人账户开户。

接口说明

适用对象：普通商户 特约商户

请求URL：{支付域名}/api/snb/openAccQuery

请求方式：POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1621873433953 | 商户号 |
| 应用ID | appId | 是 | String(24) | 0cc09bce4b0f1c0b83761c9 | 应用ID |
| 请求流水号 | channelSerialNo | 是 | String(24) |  | 个人开户提交的24位流水号 唯一不可重复 |
| 接口版本 | version | 是 | String(3) | 11.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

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
| 状态 | orgStatus | 否 | String(64） | 00 | 00-交易成功01-交易失败02-交易处理中10-待审核11-审核失败12-待小额打款13-打款失败14-待打款验证15-打款验证失败 88-交易受理 |
| 账号 | acctNbr | 否 | String(256） |  |  |
| 账户名称 | acctName | 否 | String(256） |  |  |
| 开户日期 | acctNbr | 否 | String(64 |  |  |
| 开户行名称 | bankName | 否 | String(256） |  |  |  |
| 描述 | transMsg | 否 | String(256） |  |  |

返回示例数据

{  
“code”: 0,  
“data”: {  
“orgStatus”: “”,  
“acctNbr”: “”,  
“acctName”: “”,  
“acctDate”: “”,  
“bankName”: “”  
},  
“msg”: “SUCCESS”,  
“sign”: “F4DA202C516D1F33A12F1E547C5004FD”  
}

## 个人开户换绑银行卡

商户可通过此接口 进行苏宁银行个人账户开户后换绑银行卡。

接口说明

适用对象：普通商户 特约商户

请求URL：{支付域名}/api/snb/openAccUpdate

请求方式：POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1621873433953 | 商户号 |
| 应用ID | appId | 是 | String(24) | 0cc09bce4b0f1c0b83761c9 | 应用ID |
| 请求流水号 | channelSerialNo | 是 | String(24) |  | 商户自己生成的24位流水号 唯一不可重复 |
| 开户人名称 | customerName | 是 | String(30) |  |  |
| 证件类型 | idType | 是 | String(30) | 10 | 10-身份证 |
| 证件号码 | idNo | 是 | String(32) |  |  |
| 身份证正面url | idUrlFront | 是 | String(200) |  |  |
| 身份证反面url | idUrlBack | 是 | String(200) |  |  |
| 职业代码 | profession | 是 | String(64) |  | 职业代码字典请联系客服 |
| 手机号 | phone | 是 | String(32) |  |  |
| 绑定卡银行卡号 | relCardNbr | 是 | String(32) |  |  |
| 绑定卡银行账户名 | relCardName | 是 | String(32) |  |  |
| 绑定卡开户行行号 | relCardBankNo | 是 | String(32) |  |  |
| 绑定卡开户行行名 | relCardBankName | 是 | String(32) |  |  |
| 接口版本 | version | 是 | String(3) | 11.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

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
| 账号 | acctNbr | 否 | String(64） |  |  |
| 账户名称 | acctName | 否 | String(256） |  |  |
| 开户日期 | acctNbr | 否 | String(64 |  |  |
| 开户行名称 | bankName | 否 | String(256） |  |  |

返回示例数据

{  
“code”: 0,  
“data”: {  
“acctNbr”: “”,  
“acctName”: “”,  
“acctDate”: “”,  
“bankName”: “”  
},  
“msg”: “SUCCESS”,  
“sign”: “F4DA202C516D1F33A12F1E547C5004FD”  
}