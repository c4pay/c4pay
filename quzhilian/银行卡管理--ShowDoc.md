-   查询商户银行卡接口

##### 请求URL

-   `{支付域名}/api/mch/bank/list`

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
    <span>"bankList"</span>: <span>"[{<span>\"</span>accountName<span>\"</span>:<span>\"</span>XXXXX科技有限公司<span>\"</span>,<span>\"</span>accountNo<span>\"</span>:<span>\"</span>420XXXXXXXXXX0986<span>\"</span>,<span>\"</span>accountNoType<span>\"</span>:2,<span>\"</span>bankCode<span>\"</span>:<span>\"</span>CCB<span>\"</span>,<span>\"</span>bankId<span>\"</span>:62,<span>\"</span>bankName<span>\"</span>:<span>\"</span>中国建设银行有限公司XXXXX支行<span>\"</span>,<span>\"</span>mchNo<span>\"</span>:<span>\"</span>M170XXXXX126<span>\"</span>},{<span>\"</span>accountName<span>\"</span>:<span>\"</span>朱XX<span>\"</span>,<span>\"</span>accountNo<span>\"</span>:<span>\"</span>6214XXXXXXXXX286<span>\"</span>,<span>\"</span>accountNoType<span>\"</span>:1,<span>\"</span>bankCode<span>\"</span>:<span>\"</span>BOC<span>\"</span>,<span>\"</span>bankId<span>\"</span>:63,<span>\"</span>mchNo<span>\"</span>:<span>\"</span>M170XXXXXX<span>\"</span>}]"</span>
  },
  <span>"msg"</span>: <span>"SUCCESS"</span>,
  <span>"sign"</span>: <span>"1E6DE893BEA0A87C76CF87C116144A22"</span>
}
```

##### 返回参数说明

字段值不为空会返回 完整字段参考添加银行卡接口

##### 备注

##### 简要描述

-   商户新增银行卡接口

##### 请求URL

-   `{支付域名}/api/mch/bank/add`

##### 请求方式

-   POST

请求类型：application/json

##### 参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1706842858 | 商户号 |
| 应用ID | appId | 是 | String(24) | 665bc5aebec0848abd6458f0b | 应用ID |
| 银行卡类型 | accountNoType | 是 | byte(1) | 61 | 银行卡类型: 1-对私, 2-对公 |
| 开户银行名称 | bankName | 否 | String(64) | 6中国工商银行 | 开户银行名称 |
| 开户银行编码 | bankCode | 是 | String(64) | 6ICBC | 开户银行编码 |
| 开户银行账号 | accountNo | 是 | String(64) | 66217xxxxxxxx | 开户银行账号 |
| 开户行账号名称 | accountName | 是 | String(64) | 6张三 | 开户行账号名称 |
| 开户银行联行号 | bankBranchNo | 否 | String(64) | 6中国工商银行 | 开户银行联行号 |
| 开户人证件号码 | idCardNo | 否 | String(64) | 6xxxxxxxxx | 开户人证件号码 |
| 开户人预留手机号 | phoneNo | 否 | String(64) | 6xxxxxxxx | 开户人预留手机号 |
| 备注 | remark | 否 | String(128) | 6xxxxxxxx | 备注 |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

##### 返回示例

```
{
    "<span>code</span>": <span>0</span>,
    <span>"data"</span>: {
        bankId ：卡ID
    },
    "msg": <span>"SUCCESS"</span>,
    <span>"sign"</span>: <span>"60959B9C3AE3A3ABC9DA587B1877B18B"</span>
}
```

-   商户删除银行卡接口

##### 请求URL

-   `{支付域名}/api/mch/bank/delete`

##### 请求方式

-   POST

请求类型：application/json

##### 参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1706842858 | 商户号 |
| 应用ID | appId | 是 | String(24) | 665bc5aebec0848abd6458f0b | 应用ID |
| 付款人名称 | bankId | 是 | LONG(20) | 6xxxx | 返回的绑卡ID |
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
}
```

##### 返回参数说明

##### 备注

##### 简要描述

-   商户修改银行卡接口

##### 请求URL

-   `{支付域名}/api/mch/bank/update`

##### 请求方式

-   POST

请求类型：application/json

##### 参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1706842858 | 商户号 |
| 应用ID | appId | 是 | String(24) | 665bc5aebec0848abd6458f0b | 应用ID |
| 银行卡类型 | bankId | 是 | Long(20) | 6xxxx | 新增绑卡时返回ID |
| 银行卡类型 | accountNoType | 是 | byte(1) | 61 | 银行卡类型: 1-对私, 2-对公 |
| 开户银行名称 | bankName | 否 | String(64) | 6中国工商银行 | 开户银行名称 |
| 开户银行编码 | bankCode | 是 | String(64) | 6ICBC | 开户银行编码 |
| 开户银行账号 | accountNo | 是 | String(64) | 66217xxxxxxxx | 开户银行账号 |
| 开户行账号名称 | accountName | 是 | String(64) | 6张三 | 开户行账号名称 |
| 开户银行联行号 | bankBranchNo | 否 | String(64) | 6中国工商银行 | 开户银行联行号 |
| 开户人证件号码 | idCardNo | 否 | String(64) | 6xxxxxxxxx | 开户人证件号码 |
| 开户人预留手机号 | phoneNo | 否 | String(64) | 6xxxxxxxx | 开户人预留手机号 |
| 备注 | remark | 否 | String(128) | 6xxxxxxxx | 备注 |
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

##### 简要描述

-   商户自提提现配置（支持修改配置）

##### 请求URL

-   `{支付域名}/api/mch/bank/sett`

##### 请求方式

-   POST

请求类型：application/json

##### 参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1706842858 | 商户号 |
| 应用ID | appId | 是 | String(24) | 665bc5aebec0848abd6458f0b | 应用ID |
| 是否自动提现 | selfWithdraw | 是 | byte(1) | 61 | 是否自动提现: 0: 关闭, 1: 开启 |
| 最小自助提现金额 | minTxAmount | 是 | Long(20) | 61000 | 最小自助提现金额（单位分） |
| 提现保留余额 | selfWithdrawReserveAmount | 是 | Long(20) | 61000 | 提现保留余额（单位分） |
| 提现卡配置 | bankConfigsStr | 是 | String(500) | “\[{“bankId”:绑定卡ID,”settlementRate”:0.5},{“bankId”:绑定卡ID,”settlementRate”:0.5}\]” | 提现卡配置 支付多卡按对应比列提现 总比列不能超过1 |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

bankConfigsStr示例  
“bankConfigsStr”: “\[{“bankId”:绑定卡ID,”settlementRate”:0.5},{“bankId”:绑定卡ID,”settlementRate”:0.5}\]”

##### 返回示例

```
{
    <span>"code"</span>: <span>0</span>,
    <span>"data"</span>: {},
    <span>"msg"</span>: <span>"SUCCESS"</span>,
}
```