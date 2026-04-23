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

## 代理商二级商户资料提交/变更

代理商通过该接口进行商户资料提交或商户资料变更。

接口说明

适用对象：特约商户

请求URL：{支付域名}/api/agent/openAccount

请求方式：POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 代理商商户号 | mchNo | 是 | String(30) | M1621873433953 | 代理商商户号 |
| 代理商应用ID | appId | 是 | String(24) | 60cc09bce4b0f1c0b83761c9 | 应用ID |
| 操作类型 | operationType | 是 | String(50) |  | 操作类型 0 新增商户资料提交 1商户信息变更 |
| 商户号 | merchantNo | 否 | String(32) | M1621873433953 | 当操作类型为信息变更时 不能为空 |
| 商户名称 | mchName | 是 | String(50) |  | 企业全称 |
| 商户简称 | mchShortName | 是 | String(50) |  | 企业简称 |
| 联系人姓名 | contactName | 是 | String(50) |  | 联系人姓名 |
| 联系人手机号 | contactTel | 是 | String(32) |  |  |
| 联系人邮箱 | contactEmail | 是 | String(32) |  |  |
| 受益人股东信息 | benefitinfoListDTO | 否 | String(2000) |  | 企业受益人股东信息 |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

benefitinfoListDTO 请求参数 (信息变更时不支持修改)

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 类型 | type | 是 | int | 1 | 受益人：1 2 股东：2 |
| 名称 | name | 是 | String(24) |  | 名称 |
| 手机号 | mobile | 否 | String(32) |  | 受益人必传 手机号 |
| 证件类型 | idType | 是 | String(50) |  | 居民身份证：ID\_CARD 新网营业执照：BUSINESS\_LICENCE 百信营业执照：BUSINESS\_LICENSE |
| 证件号码 | idNo | 是 | String(50) |  | 证件号码 |
| 证件生效日期 | benefitStartDate | 是 | String(50) | yyyyMMdd | 证件生效日期 |
| 证件失效日期 | benefitExpireDate | 是 | String(32) | yyyyMMdd | 格式yyyyMMdd 长期填forever |
| 最终受益人受益方式 | benefitIncomeType | 否 | String(255) |  | 受益人必填 A01:直接或间接控股25%（含）以上\\r\\nA02:通过人事、财务等其他方式对公司进行控制\\r\\nA03:高级管理人员\\r\\nA04:法人或公司负责人\\r\\nA05:其他 |
| 受益人地址 | benefitAddress | 是 | String(32) |  | 受益人必填 |
| 证件照正面 | benefitImageFont | 否 | String(200) |  | 受益人必传 证件照正面 申请百信银行时 股东必传 |
| 证件照反面 | benefitImageBack | 否 | String(200) |  | 受益人必传 证件照反面 申请百信银行时 股东必传 |

返回参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 返回状态 | code | 是 | int | 0 | 0-0 提交成功，其他-处理失败 |
| 返回信息 | msg | 否 | String(128) | 签名失败 | 具体错误原因，例如：签名失败、参数格式校验错误 |
| 签名信息 | sign | 否 | String(32) | CCD9083A6DAD9A2DA9F668C3D4517A84 | 对data内数据签名,如data为空则不返回 |
| 返回数据 | data | 否 | String(512) | {} | 返回下单数据,json格式数据 |

data数据格式

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | merchantNo | 是 | String(32) | Mxxxxxxxx | 返回平台生成商户号 |
| 商户应用ID | appId | 是 | String(32) | Mxxxxxxxx | 返回平台商户对应的应用ID |

返回示例数据

{  
“code”: 0,  
“data”: {  
“merchantNo”: “”,  
“appId”: “”  
},  
“msg”: “SUCCESS”,  
“sign”: “195BF6F112386F7FC8EA2AA7EECA1D33”  
}

## 代理商二级商户银行开户资料提交

代理商通过该接口进行二级商户上游渠道提交或商户资料变更。

接口说明

适用对象：特约商户

请求URL：{支付域名}/api/agent/openAccount

请求方式：POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 代理商商户号 | mchNo | 是 | String(30) | M1621873433953 | 代理商商户号 |
| 代理商应用ID | appId | 是 | String(24) | 60cc09bce4b0f1c0b83761c9 | 应用ID |
| 商户号 | merchantNo | 否 | String(32) | M1621873433953 | 代理商二级商户资料提交返回 |  |
| 回调通知 | notifyUrl | 是 | String(200) |  | 商户开户失败或成功时 将结果通知商户 |
| 开通入网通道编码 | openAccountCode | 是 | String(32) | YEE | YEE：易宝 LLFZPAY:连连 |
| 易宝开户扩展 | yeeOpenAccountDTO | 否 | String(2000) |  | 开通易宝时扩展参数必填 |
| 连连开户扩展参数 | llOpenAccountDTO | 否 | String(2000) |  | 开通连连时扩展参数必填 |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

yeeOpenAccountDTO 请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 企业类型 | enterpriseType | 是 | byte(2) | 0 | 企业类型 0:企业 1:个体（绑定对公卡）2：个体工商户（绑对私卡） |
| 法人名称 | legalpersonName | 是 | String(24) |  | 法人名称 |
| 法人证件号 | legalpersonId | 是 | String(32) |  | 法人证件号 |
| 法人手机号 | legalpersonPhone | 是 | String(50) |  | 法人手机号 |
| 经营省编号 | yeeProvince | 是 | String(50) |  | 经营省编号 详情见[https://open.yeepay.com/attachments/access?fileId=Vgl7WwDQsC](https://open.yeepay.com/attachments/access?fileId=Vgl7WwDQsC) |
| 经营市编号 | yeeCity | 是 | String(50) |  | 经营市编号 |
| 经营区编号 | yeeDistinguish | 是 | String(32) |  | 经营区编号 |
| 营业执照地址 | address | 是 | String(255) |  |  |
| 营业执照号码 | businessLicenseNum | 是 | String(32) |  |  |
| 商户一级行业分类 | primaryIndustryCategory | 是 | String(32) |  | 详情见[https://yeepay.feishu.cn/sheets/shtcn0YKfazt5MQkmb7VyhIMfXg](https://yeepay.feishu.cn/sheets/shtcn0YKfazt5MQkmb7VyhIMfXg) |
| 商户二级行业分类 | secondaryIndustryCategory | 是 | String(32) |  | 详情见[https://yeepay.feishu.cn/sheets/shtcn0YKfazt5MQkmb7VyhIMfXg](https://yeepay.feishu.cn/sheets/shtcn0YKfazt5MQkmb7VyhIMfXg) |
| 产品测试地址 | productTestAddress | 否 | String(32) |  | 线上收款场景 必传 |
| 产品测试账户 | productTestAccount | 否 | String(32) |  | 线上收款场景 必传 |
| 产品测试密码 | productTestPass | 否 | String(32) |  | 线上收款场景 必传 |
| 企业银行编码 | yeeBankCode | 是 | String(32) |  |  |
| 企业银行绑卡账号 | yeeBankBindCard | 是 | String(32) |  |  |
| 营业执照附件 | businessLicensePhoto | 是 | String(200) |  | 通过附件上传接口得到 URL |
| 基本开户许可证 | openAccountPhoto | 是 | String(200) |  | 通过附件上传接口得到 URL |
| 法人证件正面 | legPerCardFront | 是 | String(200) |  | 通过附件上传接口得到 URL |
| 法人证件反面 | legPerCardReverse | 是 | String(200) |  | 通过附件上传接口得到 URL |
| 付款业务协议 | agreementPhotoUrl | 是 | String(200) |  | 通过附件上传接口得到 URL |
| 付款业务系统截图 | systemScreenshotUrl | 是 | String(200) |  | 通过附件上传接口得到 URL |
| 行业资质截图 | industryQualification | 是 | String(200) |  | 通过附件上传接口得到 URL |
| 门头照片 | scenePhotoUrl | 否 | String(200) |  | 通过附件上传接口得到 URL 线下收款场景 必传 |
| 经营场所照片 | businessPlacePhotoUrl | 是 | String(200) |  | 通过附件上传接口得到 URL 线下收款场景 必传 |

llOpenAccountDTO 请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 营业执照编号 | idNo | 是 | String(50) | 0 | 企业营业执照编号 |
| 营业执照生效日期 | idStd | 是 | String(32) |  | 营业执照生效日期 YYMMDD |
| 营业执照失效日期 | idExp | 是 | String(32) |  | 营业执照失效日期 长期填99991231 |
| 企业地址 | address | 是 | String(255) |  | 企业经营地址 |
| 企业注册邮箱 | regEmail | 是 | String(50) |  |  |
| 绑定账户类型 | linkedAccttype | 是 | String(50) |  | 企业对公户：ENTERPRISE\_BANK\_ACCT 法人银行卡：LEGALREPT\_BANK\_CARD |
| 绑定银行账号 | linkedAcctno | 是 | String(32) |  | 绑定银行账号 |
| 银行编码 | linkedBankcode | 否 | String(255) |  | 银行编码(绑定账户类型为企业对公户必传) |
| 账户开户行号 | linkedBrbankno | 否 | String(32) |  | 账户开户行号(绑定账户类型为企业对公户必传) |
| 对公账户名 | linkedAcctname | 否 | String(32) |  | 对公账户名(绑定账户类型为企业对公户必传) |
| 银行预留手机号 | linkedPhone | 否 | String(32) |  | 银行预留手机号(绑定账户类型为法人银行卡必传) |
| 法人代表姓名 | legalreptName | 是 | String(32) |  | 法人代表姓名 |
| 法人手机号 | legalreptPhone | 是 | String(32) |  | 法人手机号 |
| 法人证件号 | legalreptIdno | 是 | String(32) |  | 法人证件号 |
| 法人证件开始日期 | legalreptIdstd | 是 | String(32) |  | 法人证件开始日期 YYMMDD |
| 请输入法人证件截止日期 | legalreptIdexp | 是 | String(32) |  | 请输入法人证件截止日期 长期填99991231 |
| 联系人证件号码 | contactsIdno | 是 | String(200) |  | 联系人证件号码 商户开户提交联系人证件号 |
| 企业基本户银行编码 | basicacctBankcode | 是 | String(200) |  | 企业基本户银行编码(个体工商户开户传法人银行卡银行编码) 详见 [https://open.lianlianpay.com/docs/accp/accpstandard/accp-bankcode.html](https://open.lianlianpay.com/docs/accp/accpstandard/accp-bankcode.html) |
| 企业基本户帐号 | basicacctNo | 是 | String(200) |  | 企业基本户帐号 |
| 企业规模 | scale | 是 | String(16) |  | 大型：LARGE 中型：MEDIUM 小型：SMALL 其他：OTHER |
| 行业代码 | industryCode | 是 | String(16) |  | 详情见下列行业代码说明 |
| 注册资本 | registeredCapital | 是 | String(200) |  | 注册资本(单位万元) |
| 经营范围 | businessScope | 是 | String(1500) |  | 经营范围 长度1500 |
| 法人证件国徽面附件 | idEmblem | 是 | String(255) |  | 法人证件国徽面附件URL 附件上传接口返回 |
| 法人证件人脸面附件 | idPortrait | 是 | String(200) |  | 法人证件人脸面附件 附件上传接口返回 |
| 营业执照附件 | unifiedCode | 是 | String(200) |  | 营业执照附件 附件上传接口返回 |

行业代码 枚举

| 编码 | 描述 |
| --- | --- |
| 110 | 内资-国有全资 |
| 120 | 内资-集体全资 |
| 130 | 内资-股份合作 |
| 141 | 内资-联营-国有联营 |
| 142 | 内资-联营-集体联营 |
| 143 | 内资-联营-国有与集体联营 |
| 149 | 内资-联营-其他联营 |
| 151 | 内资-有限责任(公司)-国有独资(公司) |
| 152 | 内资-有限责任(公司)-其他有限责任(公司) |
| 160 | 内资-股份有限(公司) |
| 171 | 内资-私有(私营)-独资 |
| 172 | 内资-私有(私营)-合伙 |
| 173 | 内资-私有(私营)-有限责任(公司) |
| 174 | 内资-私有(私营)-股份有限(公司) |
| 176 | 内资-其他私有 |
| 190 | 内资-其他内资 |
| 210 | 港澳台投资-内地和港澳台合资 |
| 220 | 港澳台投资-内地和港澳台合作 |
| 230 | 港澳台投资-港澳台独资 |
| 240 | 港澳台投资-港澳台投资股份有限(公司) |
| 250 | 港澳台投资-其他港澳台投资 |
| 310 | 国外投资-中外合资 |
| 320 | 国外投资-中外合作 |
| 330 | 国外投资-外资独资 |
| 340 | 国外投资-国外投资股份有限(公司) |
| 350 | 国外投资-其他国外投资 |
| 400 | 个体经营 |
| 500 | 国家党政机关 |
| 510 | 事业单位 |
| 600 | 军队 |
| 700 | 社会团体 |
| 810 | 境外公司-外资公司 |
| 820 | 境外公司-中资公司 |
| 830 | 境外公司-金融机构 |

返回参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 返回状态 | code | 是 | int | 0 | 0-0 提交成功，其他-处理失败 |
| 返回信息 | msg | 否 | String(128) | 签名失败 | 具体错误原因，例如：签名失败、参数格式校验错误 |
| 签名信息 | sign | 否 | String(32) | CCD9083A6DAD9A2DA9F668C3D4517A84 | 对data内数据签名,如data为空则不返回 |
| 返回数据 | data | 否 | String(512) | {} | 返回下单数据,json格式数据 |

data数据格式

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | merchantNo | 是 | String(32) | Mxxxxxxxx | 返回平台生成商户号 |
| 商户应用ID | appId | 是 | String(32) | Mxxxxxxxx | 返回平台商户对应的应用ID |

返回示例数据

{  
“code”: 0,  
“data”: {  
“merchantNo”: “”,  
“appId”: “”  
},  
“msg”: “SUCCESS”,  
“sign”: “195BF6F112386F7FC8EA2AA7EECA1D33”  
}

## 查询商户入网进度

代理商通过该接口查询商户申请开通的通道入网进度。

接口说明

适用对象：特约商户

请求URL：{支付域名}/api/agent/query

请求方式：POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 代理商商户号 | mchNo | 是 | String(30) | M1621873433953 | 代理商商户号 |
| 代理商应用ID | appId | 是 | String(24) | 60cc09bce4b0f1c0b83761c9 | 代理商应用ID |
| 商户号 | merchantNo | 是 | String(32) |  | 商户开户提交开户平台返回商户号 |
| 开通入网通道编码 | openAccountCode | 是 | String(32) | YEE | YEE：易宝 |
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
“merchantNo”:””,  
“mchNo”:”M1623997351”,  
“version”:”1.0”  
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
| 代理商商户号 | mchNo | 是 | String(30) | M1621873433953 | 代理商商户号 |
| 代理商应用ID | appId | 是 | String(24) | 60cc09bce4b0f1c0b83761c9 | 代理商应用ID |
| 商户号 | merchantNo | 是 | String(32) | M1621873433953 | 商户号 |
| 入网状态 | applicationStatus | 是 | String(24) |  | REVIEW\_INIT(待平台审核) REVIEWING(申请审核中),REVIEW\_BACK(申请已驳回),AGREEMENT\_SIGNING(协议待签署),BUSINESS\_OPENING(业务开通中),COMPLETED(申请已完成) |
| 审核意见 | auditOpinion | 否 | String(24) |  | 审核意见，申请已驳回时或者申请已完成时，回传的审核意见 |

返回示例数据

{  
“code”: 0,  
“data”: {  
“appId”: “6113805e42020495c62bd4cb”,  
“merchantNo”: “M1623997351”,  
“auditOpinion”: “1628818820”,  
“applicationStatus”: ‘REVIEWING’,  
},  
“msg”: “SUCCESS”,  
“sign”: “A262DBD3D6182E8A0AEC90EF820F2A5A”  
}

## 入网结果通知

当商户入网失败或成功时候，平台会向商户系统发起回调通知。如果商户系统没有正确返回，支付网关会延迟再次通知。

接口说明

适用对象：特约商户

请求URL：该链接是通过商户开户资料提交接口提交的参数notifyUrl设置，如果无法访问链接，商户系统将无法接收到支付中心的通知。

请求方式：POST

请求类型：application/x-www-form-urlencoded

通知参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 商户号 | merchantNo | 是 | String(32) |  | 代理商进件商户号 |
| 审核意见 | auditOpinion | 是 | String(200) |  | “申请已驳回”或者“申请已完成”时，回传的审核意见 |
| 审核状态 | applicationStatus | 是 | String(32) |  | REVIEW\_BACK(申请已驳回),AGREEMENT\_SIGNING(协议待签署),COMPLETED(申请已完成) |
| 签约链接 | agreementSignUrl | 否 | String(200) |  | 当申请状态为“协议待签署”时，回调给商户该协议签署地址 |

\> 返回结果

业务系统处理后同步返回给支付中心，返回字符串 success 则表示成功，返回非success则表示处理失败，支付中心会再次通知业务系统。（通知频率为0/30/60/90/120/150,单位：秒）

注意：返回的字符串必须是小写，且前后不能有空格和换行符。

通知示例数据

{  
“merchantNo”: “o6BcIwvTvIqf1zXZohc61biryWik”,  
“appId”: “6113805e42020495c62bd4cb”,  
“auditOpinion”: “”,  
“applicationStatus”: “”,  
“agreementSignUrl”: “”  
}

## 代理商二级商户下用户开户申请

代理商通过该接口进行二级商户的用户开通上游相关渠道的个人账户及绑卡操作

接口说明

适用对象：特约商户

请求URL：{支付域名}/api/agent/openPersonalAccount

请求方式：POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 代理商商户号 | mchNo | 是 | String(30) | M1621873433953 | 代理商商户号 |
| 代理商应用ID | appId | 是 | String(24) | 60cc09bce4b0f1c0b83761c9 | 应用ID |
| 商户号 | merchantNo | 是 | String(32) | M1621873433953 | 代理商二级商户资料提交返回 |
| 商户简称 | shortName | 是 | String(32) |  | 商户简称 |
| 渠道编码 | ifCode | 是 | String(32) | yee | yee：易宝 hf:汇付 |
| 个人用户名称 | signName | 是 | String(32) | 张三 | 开通个人账户的用户名称 |
| 个人证件类型 | legalLicenceType | 是 | String(32) |  | 个人证件类型 yee填 ID\_CARD hf 填00 暂只支持身份证类型 |
| 个人证件号码 | legalLicenceNo | 是 | String(64) |  | 个人身份证件号码 |
| 法人证件人像面照片 | legalLicenceFrontUrl | 否 | String(500) | 通过附件上传得到URL | 法人证件人像面照片 渠道编码为yee时必填 |
| 法人证件国徽面照片 | legalLicenceBackUrl | 否 | String(64) | 通过附件上传得到URL | 法人证件国徽面照片 渠道编码为yee时必填 |
| 个人证件有效期类型 | idValidityType | 否 | int(11) |  | 个人证件有效期类型 1：长期有效 0：非长期有效 HF 时必填 |
| 个人证件有效期开始日期 | idStr | 否 | String(64) |  | 个人证件有效期开始日期 格式：yyyyMMdd HF 时必填 |
| 个人证件有效期截止日期 | idExp | 否 | String(64) |  | 个人证件有效期截止日期 长期有效则设置为：99991231 HF 时必填 |
| 个人用户手机号 | mobile | 是 | String(32) |  | 个人用户手机号 |
| 经营所在省 | province | 否 | String(32) |  | 经营所在省编码 渠道编码为yee必填 详情见[https://open.yeepay.com/attachments/access?fileId=Vgl7WwDQsC](https://open.yeepay.com/attachments/access?fileId=Vgl7WwDQsC) |
| 经营所在市 | city | 否 | String(32) |  | 经营所在市编码 渠道编码为yee必填 |
| 经营所在区 | district | 否 | String(32) |  | 经营所在区编码 渠道编码为yee必填 |
| 地址 | address | 否 | String(255) |  | 详细地址 渠道编码为yee必填 (yee时无须包含省市区) |
| 结算银行卡号 | bankCardNo | 否 | String(64) |  | 结算银行卡号 渠道编码为yee必填 |
| 结算银行卡编码 | bankCode | 否 | String(24) | 工商银行：ICBC | 结算银行卡编码 渠道编码为yee必填 |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

返回参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 返回状态 | code | 是 | int | 0 | 0-0 提交成功，其他-处理失败 |
| 返回信息 | msg | 否 | String(128) | 签名失败 | 具体错误原因，例如：签名失败、参数格式校验错误 |
| 签名信息 | sign | 否 | String(32) | CCD9083A6DAD9A2DA9F668C3D4517A84 | 对data内数据签名,如data为空则不返回 |
| 返回数据 | data | 否 | String(512) | {} | 返回结果数据,json格式数据 |

data数据格式

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 个人商户号 | userNo | 否 | String(32) | M1621873433953 | 提交成功时返回个人商户号 |
| 入网状态 | openAccStatus | 是 | String(24) | REVIEWING(申请审核中),REVIEW\_BACK(申请已驳回) AGREEMENT\_SIGNING（待签约）,COMPLETED(申请已完成) |
| 审核意见 | auditOpinion | 否 | String(24) |  | 审核意见，申请已驳回时或者申请已完成时，回传的审核意见 |

返回示例数据

{  
“code”: 0,  
“msg”: “SUCCESS”,  
“sign”: “195BF6F112386F7FC8EA2AA7EECA1D33”,  
“data”:{}  
}

## 查询个人户入网进度

代理商通过该接口查询商户的个人开通的通道入网进度。

接口说明

适用对象：特约商户

请求URL：{支付域名}/api/agent/openPersonalAccountQuery

请求方式：POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 代理商商户号 | mchNo | 是 | String(30) | M1621873433953 | 代理商商户号 |
| 代理商应用ID | appId | 是 | String(24) | 60cc09bce4b0f1c0b83761c9 | 代理商应用ID |
| 商户号 | merchantNo | 是 | String(32) |  | 商户开户提交开户平台返回商户号 |
| 渠道编码 | ifCode | 是 | String(32) | yee | yee：易宝 hf：汇付 |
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
“merchantNo”:””,  
“mchNo”:”M1623997351”,  
“version”:”1.0”  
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
| 商户号 | merchantNo | 是 | String(32) |  | 商户号 |
| 入网状态 | applicationStatus | 是 | String(24) |  | REVIEW\_INIT(待平台审核) REVIEWING(申请审核中),REVIEW\_BACK(申请已驳回),AGREEMENT\_SIGNING(协议待签署),BUSINESS\_OPENING(业务开通中),COMPLETED(申请已完成) |
| 审核意见 | auditOpinion | 否 | String(24) |  | 审核意见，申请已驳回时或者申请已完成时，回传的审核意见 AGREEMENT\_SIGNING为签约链接 |

返回示例数据

{  
“code”: 0,  
“data”: {  
“appId”: “6113805e42020495c62bd4cb”,  
“merchantNo”: “M1623997351”,  
“auditOpinion”: “1628818820”,  
“applicationStatus”: ‘REVIEWING’,  
},  
“msg”: “SUCCESS”,  
“sign”: “A262DBD3D6182E8A0AEC90EF820F2A5A”  
}

## 代理商二级商户下用户绑卡申请

代理商通过该接口进行二级商户的用户开通的个人账户绑卡操作

接口说明

适用对象：特约商户

请求URL：{支付域名}/api/agent/openPersonalAccount

请求方式：POST

请求类型：application/json

请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 代理商商户号 | mchNo | 是 | String(30) | M1621873433953 | 代理商商户号 |
| 代理商应用ID | appId | 是 | String(24) | 60cc09bce4b0f1c0b83761c9 | 应用ID |
| 商户号 | merchantNo | 是 | String(32) | M1621873433953 | 代理商二级商户资料提交返回 |
| 用户编号 | userNo | 是 | String(32) | XXXXXX | 个人开户提交返回 |
| 渠道编码 | ifCode | 是 | String(32) | yee | yee：易宝 hf:汇付 |
| 经营所在省 | province | 否 | String(32) |  | 绑卡银行所在省编码 渠道编码为hf必填 详情见[https://open.yeepay.com/attachments/access?fileId=Vgl7WwDQsC](https://open.yeepay.com/attachments/access?fileId=Vgl7WwDQsC) |
| 经营所在市 | city | 否 | String(32) |  | 绑卡银行所在市编码 渠道编码为hf必填 |
| 操作类型 | bankCardOperateType | 是 | String(32) |  | ADD：添加提现卡 MODIFY：修改提现卡 CANCELLED：注销提现卡 |
| 易宝绑定扩展参数 | yeeBindCardDTO | 否 | String(2000) |  | 易宝绑定扩展参数 渠道编码为yee时必填 |
| 汇付绑定扩展参数 | hfBindCardDTO | 否 | String(2000) |  | 汇付绑定扩展参数 渠道编码为hf时必填 |
| 请求时间 | reqTime | 是 | long | 1622016572190 | 请求接口时间,13位时间戳 |
| 接口版本 | version | 是 | String(3) | 1.0 | 接口版本号，固定：1.0 |
| 签名 | sign | 是 | String(32) | C380BEC2BFD727A4B6845133519F3AD6 | 签名值，详见签名算法 |
| 签名类型 | signType | 是 | String(32) | MD5 | 签名类型，目前只支持MD5方式 |

yeeBindCardDTO 请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 提现银行卡号 | accountNo | 是 | String(64) |  | 提现银行卡号 |
| 提现银行卡编码 | txBankCode | 是 | String(64) | 工商银行：ICBC | 提现银行卡编码 |
| 提现银行卡类型 | txAccountNoType | 是 | int(11) |  | 提现银行卡类型 1-对私, 2-对公 |

hfBindCardDTO 请求参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 用户所绑定商户汇付ID | hfId | 是 | String(64) |  | 用户所绑定的商户汇付ID |
| 提现银行卡类型 | accountNoType | 是 | String(50) |  | 提现银行卡类型 0：对公，1：对私，2：对私非法人；个人商户/用户不支持对公类型，对私非法人类型 |
| 结算银行卡号 | bankCardNo | 是 | String(64) |  | 结算银行卡号 |
| 结算银行卡编码 | bankCode | 是 | String(24) |  | 卡类型对私必填,具体见下文件 |
| 支行联行号 | branchCode | 是 | String(64) |  | 卡类型对私必填 具体见下文件 |

汇付银行卡编码文件如下  
[https://dev.quzhilian.net/showdoc/bankcode.xlsx](https://dev.quzhilian.net/showdoc/bankcode.xlsx)  
汇付银行支行联行号  
[https://dev.quzhilian.net/showdoc/bankbranchcode.xlsx](https://dev.quzhilian.net/showdoc/bankbranchcode.xlsx)

职业代码 枚举

| 编码 | 描述 |
| --- | --- |
| 01 | 公务员 |
| 02 | 事业单位员工 |
| 03 | 企业高管 |
| 04 | 私营业主 |
| 05 | 金融从业人员 |
| 06 | 律师 |
| 07 | 会计师 |
| 08 | 医护人员 |
| 09 | 学生 |
| 10 | 公司员工 |
| 11 | 商业服务 |
| 12 | 工人 |
| 13 | 农林牧副渔 |
| 14 | 军人武警 |
| 15 | 文体工作者 |
| 16 | 家庭主妇 |
| 17 | 退休 |
| 18 | 自由职业者 |
| 19 | 其他 |
| 20 | 司机 |

返回参数

| 字段名 | 变量名 | 必填 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 返回状态 | code | 是 | int | 0 | 0-0 成功，其他-处理失败 |
| 返回信息 | msg | 否 | String(128) | 签名失败 | 具体错误原因，例如：签名失败、参数格式校验错误 |
| 签名信息 | sign | 否 | String(32) | CCD9083A6DAD9A2DA9F668C3D4517A84 | 对data内数据签名,如data为空则不返回 |
| 返回数据 | data | 否 | String(512) | {} | 返回结果数据,json格式数据 |

返回示例数据

{  
“code”: 0,  
“msg”: “SUCCESS”,  
“sign”: “195BF6F112386F7FC8EA2AA7EECA1D33”,  
“data”:{}  
}