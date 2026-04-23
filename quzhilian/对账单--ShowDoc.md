## 对账单

用于获取前一日的交易、转账对账单

接口说明

适用对象：普通商户

请求URL：{支付域名}/api/mch/bill

请求方式：POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1621873433953 | 商户号 |
| 应用ID | appId | 是 | String(24) | 60cc09bce4b0f1c0b83761c9 | 应用ID |
| 日期 | dayString | 否 | String(64) | 2017-09-09 | 查询账单日期 不传默认前一天 |
| 账单类型 | dataType | 是 | String(64) | APY | PAY:交易 TRANSFER:转账 |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

请求示例数据

{  
“appId”:”60cc3ba74ee0e6685f57eb1e”,  
“sign”:”D3C0CC231F3FC3D033650699BA099B39”,  
“signType”:”MD5”,  
“reqTime”:”1629106457”,  
“dayString”:”2024-06-18”  
“dataType”:”PAY”  
“mchNo”:”M1623997351”,  
“version”:”1.0”  
}

格式：application/octet-stream

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| \- | \- | 是 | \- | \- | \-文件流 |