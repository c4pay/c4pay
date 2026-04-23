##### 简要描述

-   商户账户余额查询接口

##### 请求URL

-   `{支付域名}/api/mch/queryBalance`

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
        <span>"balanceList"</span>: [{
            <span>"appId"</span>: <span>"65bc5aebec0848abd6458f0b"</span>,
            <span>"balance"</span>: <span>"14.00"</span>,
            <span>"unsettledBalance"</span>: <span>"14.00"</span>,
            <span>"merchantFrozenBalance"</span>: <span>"出款中余额"</span>,
            <span>"busFrozenMoney"</span>: <span>"业务冻结余额"</span>,
            <span>"ifCode"</span>: <span>"kdpay"</span>,
            <span>"mchNo"</span>: <span>"M1706842858"</span>
        }, {
            <span>"appId"</span>: <span>"65bc5aebec0848abd6458f0b"</span>,
            <span>"balance"</span>: <span>"10.00"</span>,
            <span>"unsettledBalance"</span>: <span>"14.00"</span>,
            <span>"merchantFrozenBalance"</span>: <span>"出款中余额"</span>,
            <span>"busFrozenMoney"</span>: <span>"业务冻结余额"</span>,
            <span>"ifCode"</span>: <span>"yeeh5pay"</span>,
            <span>"mchNo"</span>: <span>"M1706842858"</span>
        }]
    },
    <span>"msg"</span>: <span>"SUCCESS"</span>,
    <span>"sign"</span>: <span>"60959B9C3AE3A3ABC9DA587B1877B18B"</span>
}
```

##### 返回参数说明

balance 单位为元

##### 备注

-   更多返回错误代码请看首页的错误代码描述