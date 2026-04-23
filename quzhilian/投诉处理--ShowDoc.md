## 获取投诉单列表

当用户投诉时，可调用此接口获取投诉单记录

接口说明

适用对象：普通商户

请求URL：{支付域名}/api/complaint/list

请求方式：POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1621873433953 | 商户号 |
| 应用ID | appId | 是 | String(24) | 60cc09bce4b0f1c0b83761c9 | 应用ID |
| 商户订单号 | merchantOrderNo | 否 | String(64) |  | 被投诉的商户订单号 |
| 投诉单开始时间 | createdStart | 是 | String(64) |  | 2025-03-31 00:00:00 |
| 投诉单结束时间 | createdEnd | 是 | String(64) |  | 2025-03-31 23:59:59 |
| 页码 | page | 是 | String(64) |  | 页码 |
| 每页数量 | limit | 是 | String(64) |  | 每页数量范围【1,20】 |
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
| 返回数据 | data | 否 | String(512) | {} | 返回下单数据,json格式数据 |

data数据

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 查询总数 | count | 是 | int | 0 | 查询总记录数 |
| 投诉单记录 | complaintList | 是 | list | {} | 投诉单记录 |

投诉单参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | merchantNo | 是 | String(30) | M1621873433953 | 商户号 |
| 渠道编码 | ifCode | 是 | String(30) | yeeh5pay | 渠道编码 |
| 商户订单号 | mchOrderNo | 是 | String(30) | 20160427210604000490 | 商户生成的订单号 |
| 投诉单号 | complaintNo | 是 | String(64) |  |  |
| 投诉单号 | complaintSource | 否 | String(64) |  | WECHAT\_MINI\_PROGRAM：微信小程序 |
| 投诉的具体详情 | complaintDetail | 是 | String(2000） | 100 |  |
| 投诉单状态 | complaintState | 是 | String(32) | PENDING | PENDING:待处理PROCESSING:处理中PROCESSED:已处理完成 |
| 投诉人联系方式 | complaintContact | 是 | String(11) |  |  |
| 订单金额 | amount | 是 | String(20) |  | 单位（元） |
| 平台订单号 | merchantOrderNo | 是 | String(64) |  |  |
| 银行订单号 | bankOrderNo | 是 | String(64) |  |  |
| 渠道报备商户号 | channelMerchantNo | 是 | String(64) |  | 被诉的微信/支付宝商户号 |
| 投诉人openid | complaintOpenId | 是 | String(64) |  | 诉人在微信商户appid下的唯一标识示 |
| 用户投诉次数 | complaintCount | 是 | int | 2 | 用户投诉次数 |
| 投诉时间 | complaintTime | 是 | String(64) |  |  |
| 是否有待回复留言 | isResponse | 否 | Boolean |  |  |
| 通知类型 | actionType | 否 | String(64) | CREATE\_COMPLAINT | 常规通知：CREATE\_COMPLAINT：用户提交投诉CONTINUE\_COMPLAINT：用户继续投诉USER\_RESPONSE：用户新留言RESPONSE\_BY\_PLATFORM：平台新留言SELLER\_REFUND：商户发起全额退款MERCHANT\_RESPONSE：商户新回复MERCHANT\_CONFIRM\_COMPLETE：商户反馈处理完成 |

## 易宝投诉单回复附件上传

-   附件上传接口 图片不能超过4M

##### 请求URL

-   `{支付域名}/api/yeeFile/upload`

##### 请求方式

-   POST

请求类型：multipart/form-data

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1621873433953 | 商户号 |
| 应用ID | appId | 是 | String(24) |  | 图片附件 |
| 图片附件 | merQual | 是 | file |  | 文件 |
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
| 返回数据 | data | 否 | String(512) | {} | 图片URL |

##### 返回示例

```
{
    <span>"code"</span>: <span>0</span>,
    <span>"data"</span>: <span>"附件链接"</span>,
    <span>"msg"</span>: <span>"SUCCESS"</span>,
    <span>"sign"</span>: <span>"60959B9C3AE3A3ABC9DA587B1877B18B"</span>
}
```

## 回复投诉单消息

当用户投诉时，可调用此接口进行回应，或进行申诉

接口说明

适用对象：普通商户

请求URL：{支付域名}/api/complaint/feedback

请求方式：POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1621873433953 | 商户号 |
| 应用ID | appId | 是 | String(24) | 60cc09bce4b0f1c0b83761c9 | 应用ID |
| 商户订单号 | mchOrderNo | 是 | String(64) |  | 被投诉的订单号 商户生成的订单号 |
| 投诉订单号 | complaintNo | 是 | String(64) |  |  |
| 回复内容 | feedbackContent | 是 | String(2000) |  |  |
| 图片URL | imageList | 否 | String(2000) | \[“[https://qpic.cn/xx1","https://qpic.cn/xxx2](https://qpic.cn/xx1%22,%22https://qpic.cn/xxx2)“\] | 最多4张图片 调用投诉单回复附件上传 |
| 投诉单反馈类型 | feedbackType | 是 | String(64) |  | GENERAL:普通回复(用于商户回复用户处理方案) CLOSE:关单回复(用于商户回复用户处理方案同时认为此投诉已解决，进行关闭投诉单处理) |
| 回复类型 | operateType | 是 | String(64) |  | MERCHANT\_RESPOND\_COMPLAINT：商家回应投诉 MERCHANT\_SUPPLY\_REFUND：商家提交退款凭证 MERCHANT\_APPEAL：商家申诉 MERCHANT\_SUPPLY\_PROOF：商家补充凭证 |
| 操作 | bussiHandle | 否 | String(64) |  | 1：同意和解 2：拒绝和解 complaintSource值为WECHAT\_MINI\_PROGRAM 可以填写 否则填写无效 |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

operateType 参数说明  
complaintSource值 必填

返回参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 返回状态 | code | 是 | int | 0 | 0-处理成功，其他-处理有误，详见错误码 |
| 返回信息 | msg | 否 | String(128) | 签名失败 | 具体错误原因，例如：签名失败、参数格式校验错误 |
| 签名信息 | sign | 否 | String(32) | CCD9083A6DAD9A2DA9F668C3D4517A84 | 对data内数据签名,如data为空则不返回 |
| 返回数据 | data | 否 | String(512) | {} | 返回下单数据,json格式数据 |

## 获取投诉单协商历史记录

-   商户可通过调用此接口，查询指定投诉的用户/商户协商历史，输出查询结果，方便商户根据处理历史来制定后续处理方案。

##### 请求URL

-   `{支付域名}/api/complaint/negotiationHistory`

##### 请求方式

-   POST

请求类型：application/json

##### 参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1706842858 | 商户号 |
| 应用ID | appId | 是 | String(24) | 665bc5aebec0848abd6458f0b | 应用ID |
| 投诉单号 | complaintNo | 是 | String(32) | 665bc5aebec0848abd6458f0b | 投诉单号 |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

返回参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 返回状态 | code | 是 | int | 0 | 0-处理成功，其他-处理有误，详见错误码 |
| 返回信息 | msg | 否 | String(128) | 签名失败 | 具体错误原因，例如：签名失败、参数格式校验错误 |
| 返回数据 | data | 否 | String |  | 例:\[{“operator”:”操作人”,”operateTime”:”2022-06-30 18:19:01”,”operateType”:”操作类型”,”operateDetails”:”操作内容详情”,”imageList”:”\[\\”图片凭证1\\”,\\”图片凭证2\\”\]”,”logId”:”操作流水号”,”complaintMediaDTO”:”{\\”mediaUrlList\\”:\[\\”媒体文件请求url\\”\],\\”mediaType\\”:\\”媒体文件业务类型\\”}”}\] |

操作类型 参考  
OPERATE\_TYPE\_MAP:{  
USER\_CREATE\_COMPLAINT: ‘用户提交投诉’,  
USER\_CONTINUE\_COMPLAINT: ‘用户继续投诉’,  
USER\_RESPONSE: ‘用户留言’,  
PLATFORM\_RESPONSE: ‘平台留言’,  
MERCHANT\_RESPONSE: ‘商户留言’,  
MERCHANT\_CONFIRM\_COMPLETE: ‘商户申请结单’,  
USER\_CREATE\_COMPLAINT\_SYSTEM\_MESSAGE: ‘用户提交投诉（系统通知）’,  
COMPLAINT\_FULL\_REFUNDED\_SYSTEM\_MESSAGE: ‘已发起全额退款（系统通知）’,  
USER\_CONTINUE\_COMPLAINT\_SYSTEM\_MESSAGE: ‘用户继续投诉（系统通知）’,  
USER\_REVOKE\_COMPLAINT: ‘用户主动撤诉’,  
USER\_COMFIRM\_COMPLAINT: ‘用户确认解决’,  
PLATFORM\_HELP\_APPLICATION: ‘平台催办’,  
USER\_APPLY\_PLATFORM\_HELP: ‘用户申请平台协助’,  
MERCHANT\_APPROVE\_REFUND: ‘商户同意退款’,  
MERCHANT\_REFUSE\_RERUND: ‘商户拒绝退款’,  
USER\_SUBMIT\_SATISFACTION: ‘用户提交满意度评分’,  
SERVICE\_ORDER\_CANCEL: ‘服务订单已取消’,  
SERVICE\_ORDER\_COMPLETE: ‘服务订单已完成’,  
COMPLAINT\_PARTIAL\_REFUNDED\_SYSTEM\_MESSAGE: ‘已发起部分退款（系统通知）’,  
COMPLAINT\_REFUND\_RECEIVED\_SYSTEM\_MESSAGE: ‘退款已到账（系统通知）’,  
COMPLAINT\_ENTRUSTED\_REFUND\_SYSTEM\_MESSAGE: ‘已委托退款（系统通知）’,  
USER\_APPLY\_PLATFORM\_SERVICE: ‘用户申请平台协助’,  
USER\_CANCEL\_PLATFORM\_SERVICE: ‘用户取消平台协助’,  
PLATFORM\_SERVICE\_FINISHED: ‘客服结束协助’,  
1: ‘用户发起投诉’,  
2: ‘用户补充留言’,  
3: ‘商家补充留言’,  
7: ‘用户补充凭证’,  
8: ‘商家补充凭证’,  
11: ‘用户申请平台客服协助’,  
12: ‘用户撤销投诉’,  
13: ‘平台客服处理中’,  
14: ‘待用户补充凭证’,  
16: ‘待商家补充凭证’,  
18: ‘平台要求双方补充凭证’,  
26: ‘平台核实处理凭证异常，投诉关闭，请商家自行联系用户解决问题，保障用户体验’,  
30: ‘平台已核实此投诉非商家责任，投诉已完结’,  
31: ‘平台已核实此投诉为商家责任，待上传处理凭证/待用户退货中’,  
32: ‘平台已核实此投诉为商家责任，待上传处理凭证/待用户退货中’,  
33: ‘平台已核实此投诉非商家责任，投诉已完结’,  
36: ‘平台已核实处理凭证，投诉完结’,  
37: ‘平台核实处理凭证异常，投诉关闭，请商家自行联系用户解决问题，保障用户体验’,  
101: ‘商家超时未回应投诉’,  
104: ‘用户认可处理结果，投诉已完结’,  
107: ‘商家超时未提交投诉处理凭证，平台客服处理中’,  
108: ‘用户超时未确认商家回应结果，投诉已完结’,  
109: ‘商家已回应投诉’,  
110: ‘商家提交投诉处理凭证’,  
111: ‘用户补充凭证超时’,  
112: ‘商家补充凭证超时’,  
113: ‘双方补充凭证超时’,  
118: ‘商责自动赔付’  
},  
投诉单状态说明  
// 易宝渠道投诉单状态  
PENDING: ‘待处理’  
PROCESSED:’已处理完成’  
PROCESSING: ‘处理中’

// 微信小程序渠道 投诉单状态  
101: ‘平台客服处理中’  
102: ‘用户取消申请’  
103: ‘平台客服处理中’  
104: ‘平台客服处理中’  
105: ‘平台客服处理中’  
106: ‘待商家补充凭证’  
107: ‘平台客服处理中’  
108: ‘待双方补充凭证’  
109:’平台客服处理中’  
112: ‘投诉已完结’  
115: ‘投诉已完结’  
116: ‘投诉已完结’  
201: ‘待处理’  
202: ‘商家超时未回应，待用户确认’  
203: ‘已回应,待用户确认’  
204: ‘已回应,待用户确认’  
205: ‘投诉已完结’  
206: ‘平台已判定为商责，待上传处理凭证’  
207: ‘平台客服核实凭证中’  
208: ‘超时未上传凭证’  
209: ‘投诉已关闭’  
305: ‘平台客服处理中’  
307: ‘平台客服处理中’  
308: ‘平台已判定为商责，待用户退货中’  
309:’平台已判定为商责，待用户退货中’  
310: ‘平台客服处理中’  
311: ‘签收异常’  
312: ‘平台判定商家责任，平台退款中’

## 投诉单协商历史中图片下载

-   仅支持微信；消费者微信投诉相关图片都可以通过该接口进行下载。 视频暂不支持下载 **调用该接口下载附件时 先调用协商历史接口获得最新的附件URL**

##### 请求URL

-   `{支付域名}/api/complaint/downloadPic`

##### 请求方式

-   POST

请求类型：application/json

##### 参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | mchNo | 是 | String(30) | M1706842858 | 商户号 |
| 应用ID | appId | 是 | String(24) | 665bc5aebec0848abd6458f0b | 应用ID |
| 投诉单号 | complaintNo | 是 | String(32) | 665bc5aebec0848abd6458f0b | 投诉单号 |
| 媒体文件请求URL | pictureUrl | 是 | String(2000） | 媒体文件请求URL |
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
| 返回数据 | data | 否 | String(512) | {} | 返回下单数据,json格式数据 |

data数据格式

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 图片 | picture | 是 | String |  | 文件的标准数据流，base64编码,使用时需先进行base64解码 |
| 图片类型 | pictureType | 是 | String | 665bc5aebec0848abd6458f0b | 图片类型可选项如下:jpg:JPGjpeg:JPEG格式png:PNG格式bmp:BMP格式 |

## 投诉消息通知

当订单成功时，用户对订单发起投诉时的消息回调通知。

接口说明

适用对象：普通商户 特约商户

请求方式：POST

请求类型：application/x-www-form-urlencoded

通知参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | merchantNo | 是 | String(30) | M1621873433953 | 商户号 |
| 商户订单号 | mchOrderNo | 是 | String(30) | 20160427210604000490 | 商户生成的订单号 |
| 投诉单号 | complaintNo | 是 | String(64) |  |  |
| 投诉的具体详情 | complaintDetail | 是 | String(2000） | 100 |  |
| 投诉单状态 | complaintState | 是 | String(32) | PENDING | PENDING:待处理PROCESSING:处理中PROCESSED:已处理完成 |
| 投诉人联系方式 | complaintContact | 是 | String(11) |  |  |
| 订单金额 | amount | 是 | String(20) |  | 单位（元） |
| 平台订单号 | merchantOrderNo | 是 | String(64) |  |  |
| 银行订单号 | bankOrderNo | 是 | String(64) |  |  |
| 渠道报备商户号 | channelMerchantNo | 是 | String(64) |  | 被诉的微信/支付宝商户号 |
| 投诉人openid | complaintOpenId | 是 | String(64) |  | 诉人在微信商户appid下的唯一标识示 |
| 用户投诉次数 | complaintCount | 是 | int | 2 | 用户投诉次数 |
| 投诉时间 | complaintTime | 是 | String(64) |  |  |
| 是否有待回复留言 | isResponse | 否 | Boolean |  |  |
| 通知类型 | actionType | 否 | String(64) |  | 常规通知：CREATE\_COMPLAINT：用户提交投诉CONTINUE\_COMPLAINT：用户继续投诉USER\_RESPONSE：用户新留言RESPONSE\_BY\_PLATFORM：平台新留言SELLER\_REFUND：商户发起全额退款MERCHANT\_RESPONSE：商户新回复MERCHANT\_CONFIRM\_COMPLETE：商户反馈处理完成 |

PS：> 返回结果  
业务系统处理后同步返回给支付中心，返回字符串 success 则表示成功，返回非success则表示处理失败，支付中心会再次通知业务系统。（通知频率为0/30/60/90/120/150,单位：秒）  
注意：返回的字符串必须是小写，且前后不能有空格和换行符。