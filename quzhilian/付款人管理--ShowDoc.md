## 附件上传

-   附件上传接口

##### 请求URL

-   `{支付域名}/api/file/upload`

##### 请求方式

-   POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1621873433953 | 商户号 |
| 应用ID | appId | 是 | String(24) |  | 图片附件 |
| 图片附件 | merQual | 是 | file |  | 不参与签名 |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

返回参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 返回状态 | code | 是 | int | 0 | 0-处理成功，其他-处理有误，详见错误码 |
| 返回信息 | msg | 否 | String(128) | 签名失败 | 具体错误原因，例如：签名失败、参数格式校验错误 |
| 签名信息 | sign | 否 | String(32) | CCD9083A6DAD9A2DA9F668C3D4517A84 | 对data内数据签名,如data为空则不返回 |
| 返回数据 | data | 否 | String(512) | {} | 附件信息 |

data数据格式

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 附件URL | fileUrl | 是 | String(255) |  | 附件URL |

##### 返回示例

```
{
    <span>"code"</span>: <span>0</span>,
    <span>"data"</span>: {
        <span>"fileUrl"</span>:<span>"https://#/api/anon/localOssFiles/cert/eb204c7e-485c-4668-b500-33554031dbf9.png"</span>
    },
    <span>"msg"</span>: <span>"SUCCESS"</span>,
    <span>"sign"</span>: <span>"60959B9C3AE3A3ABC9DA587B1877B18B"</span>
}
```

##### 返回参数说明

##### 备注

-   更多返回错误代码请看首页的错误代码描述

##### 简要描述

-   商户新增付款人接口

##### 请求URL

-   `{支付域名}/api/mch/payer/add`

##### 请求方式

-   POST

请求类型：application/json

##### 参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1706842858 | 商户号 |
| 应用ID | appId | 是 | String(24) | 665bc5aebec0848abd6458f0b | 应用ID |
| 付款人名称 | payeeName | 是 | String(64) | &#54 xxxx | 付款人名称 |
| 付款人账号 | payeeNo | 是 | String(64) | &#54 xxxx | 付款人账号 |
| 合作鞋子链接 | paymentAgreement | 是 | String(500) | &#54 xxxx | 通过附件上传获取的URL（/api/file/upload） |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

##### 返回示例

```
{
    "<span>code</span>": <span>0</span>,
    <span>"data"</span>: {
        payeeId ：付款人ID
    },
    "msg": <span>"SUCCESS"</span>,
    <span>"sign"</span>: <span>"60959B9C3AE3A3ABC9DA587B1877B18B"</span>
}
```

-   商户删除付款人接口

##### 请求URL

-   `{支付域名}/api/mch/payer/delete`

##### 请求方式

-   POST

请求类型：application/json

##### 参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1706842858 | 商户号 |
| 应用ID | appId | 是 | String(24) | 665bc5aebec0848abd6458f0b | 应用ID |
| 付款人名称 | payeeId | 是 | String(64) | &#54 xxxx | 付款人ID |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

##### 返回示例

```
{
    <span>"code"</span>: <span>0</span>,
    <span>"data"</span>: {},
    <span>"msg"</span>: <span>"SUCCESS"</span>,
    <span>"sign"</span>: <span>"60959B9C3AE3A3ABC9DA587B1877B18B"</span>
}
```

##### 返回参数说明

##### 备注

-   更多返回错误代码请看首页的错误代码描述