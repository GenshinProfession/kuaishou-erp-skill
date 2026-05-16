# 短信API

模块: `open.public.*`
接口数量: 12

---

## open.public.template.view
**查询公共模板**

查询公共模板

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_sms`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| templateId | Long | 否 | 1 | 模板id |
| pageNum | Integer | 是 | 1 | 页码 |
| pageSize | Integer | 是 | 10 | 每页大小 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| smsPublicTemplateInfoList | List<SmsPublicTemplateInfo> | 否 | [] | 公共模板信息 |
| total | Long | 否 | 10 | 总量 |

---

## open.sms.batch.send
**批量发送短信**

批量发送短信

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_sms`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| signId | Long | 是 | 123 | 签名id |
| templateParam | String | 否 | {"code":"1234"} | 模板参数 json |
| templateId | Long | 是 | 432323 | 模板id |
| itemRequest | List<SmsItemRequest> | 否 | [] | 发送手机号，最大20个 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| sendItemResponse | List<SmsSendResponse> | 否 | [] | 短信发送结果 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1001 | 手机号格式错误 |
| 72000 | 余额不足，请充值 |
| 72007 | 短信模板不存在 |

---

## open.sms.crowd.send
**发送短信给指定人群包**

通过人群包id给指定人群发送短信

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_sms`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| signId | Long | 是 | 123 | 签名id |
| templateId | Long | 是 | 432323 | 模板id |
| templateParam | String | 否 | {"code":"1234"} | 模板参数，json格式 |
| crowdId | Long | 是 | 3333 | 人群包id |
| extra | String | 否 | abcdef | 额外扩展字段，最大长度60 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |

---

## open.sms.express.send
**发送物流短信**

根据物流运单号发送物流短信，需要和平台对接联调

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_sms`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| signId | Long | 是 | 123 | 签名id |
| templateId | Long | 是 | 432323 | 模板id |
| templateParam | String | 否 | {"code":"1234"} | 模板参数，json格式 |
| waybillCode | String | 是 | SF123456789 | 运单号 |
| extra | String | 否 | abcdef | 额外扩展字段，最大长度60 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| messageId | Long | 否 | 432423423 | 消息id |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1001 | 模板缺少变量参数 |
| 1002 | 获取手机号失败 |
| 72000 | 余额不足，请充值 |
| 72001 | 扣费失败 |
| 72002 | 存在敏感词 |
| 72003 | 短信发送异常 |
| 72044 | 内容包含违规信息 |

---

## open.sms.send
**发送短信**

根据用户密文手机号发送短信

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_sms`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| signId | Long | 是 | 123 | 签名id |
| templateId | Long | 是 | 432323 | 模板id |
| templateParam | String | 否 | {"code":"1234"} | 模板参数，json格式 |
| mobile | String | 是 | 12093191111 | 手机号，既可以是明文也可以是密文(平台接口返回的手机号密文) |
| extra | String | 否 | abcdef | 额外扩展字段，最大长度60 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| messageId | Long | 否 | 432423423 | 消息id |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1001 | 手机号格式错误 |
| 72000 | 余额不足，请充值 |
| 72002 | 存在敏感词 |
| 72004 | 短信签名未审核通过 |
| 72005 | 短信模板未审核通过 |
| 72006 | 短信签名不存在 |
| 72008 | 请使用自己申请的短信签名 |
| 72044 | 内容包含违规信息 |
| 72045 | 商家账号异常，不支持发送 |

---

## open.sms.send.result
**查询短信发送结果**

查询短信发送结果

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_sms`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| messageId | Long | 否 | 234532432 | 消息id |
| templateId | Long | 否 | 2321 | 模板id |
| signId | Long | 否 | 2222 | 签名id |
| mobile | String | 否 | "12093191111" | 手机号，既可以是明文也可以是密文(平台接口返回的手机密文) |
| status | Integer | 否 | 1 | 短信状态：1未回执 2发送成功 3发送失败 |
| startTime | Long | 是 | 16432423432 | 开始时间(只能查最近1个月的记录) |
| endTime | Long | 是 | 17432423423 | 结束时间（开始时间与结束时间间隔不能大于7天） |
| pageNum | Integer | 是 | 1 | 页数 |
| pageSize | Integer | 是 | 10 | 每页多少条，最大50 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| smsResultDataList | List<SmsResultData> | 否 | [] | 短信结果列表 |
| total | Long | 否 | 100 | 总数 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 72033 | 只能查询近30天的数据 |

---

## open.sms.sign.apply.create
**申请短信签名**

短信签名申请接口，请注意短信签名名称必须要和快手小店店铺名称一致，短信签名规范参考文档 [短信解决方案@https://open.kwaixiaodian.com/solution/detail?pageSign=be565dfc5ca82ebb4683bc208f7929051642645445920#section-7]

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_sms`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| sign | String | 是 | 天天芒果官方旗舰店 | 申请的短信签名，要和商家的店铺名称一致，不允许申请账号昵称或和商家商品无关的任何签名 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| sign | String | 否 | 天天芒果官方旗舰店 | 申请的短信签名 |
| status | Integer | 否 | 1 | 审核状态， 1审核中，2已通过 3已拒绝 |
| signId | Long | 否 | 123456 | 签名申请单id |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 72016 | 添加短信签名失败 |
| 72032 | 签名长度不合法 |
| 72034 | 已经申请过该签名，请勿重复申请 |
| 72045 | 商家账号异常，不支持发送 |

---

## open.sms.sign.delete
**删除短信签名**

删除短信签名

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_sms`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| signId | Long | 是 | 123456 | 签名id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |

---

## open.sms.sign.view
**查询短信签名**

根据短信签名内容或ID查询短信签名详情和审核状态

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_sms`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| signLike | String | 否 | 快手小店 | 签名的模糊搜索 |
| pageNum | Integer | 是 | 1 | 页码 |
| pageSize | Integer | 是 | 10 | 每页大小 |
| signId | Long | 否 | 123 | 签名id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| total | Long | 否 | 10 | 总数 |
| smsSignInfoList | List<SmsSignInfo> | 否 | [] | 签名列表 |

---

## open.sms.template.apply.create
**申请短信模板**

申请短信模板，营销推广类短信必须以”拒收请回复R”结尾

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_sms`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| templateName | String | 是 | 模板名称 | 模板名称 |
| templateContent | String | 是 | 您的订单{orderId}已发送 | 模板内容，当模板类型为1-推广类，模板内容必须以“拒收请回复R”结尾 |
| templateType | Integer | 是 | 1 | 模板类型 1 推广类 2 通知类 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| templateId | Long | 否 | 123456 | 模板id |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 72024 | 签名标题或内容为空 |
| 72028 | 已经申请过该模板 |
| 72030 | 模板中包含特殊字符 |
| 72042 | 缺少关键字 |

---

## open.sms.template.delete
**删除短信模板**

删除短信模板

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_sms`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| templateId | Long | 是 | 123456 | 模板id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |

---

## open.sms.template.view
**查询短信模板**

查询短信模板

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_sms`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| templateId | Long | 否 | 123456 | 模板id |
| templateName | String | 否 | 模板名称 | 模板名称 |
| pageNum | Integer | 是 | 1 | 页码 |
| pageSize | Integer | 是 | 10 | 页面大小 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| smsTemplateInfoList | List<SmsTemplateInfo> | 否 | [] | 模板列表 |
| total | Long | 否 | 10 | 总量 |

---
