# 安全API

模块: `open.security.*`
接口数量: 6

---

## open.security.instant.decrypt.batch
**批量解密时效密文信息**

批量解密时效密文信息

- 请求方式: `POST`
- 版本: 1
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| decryptDataList | List<PeriodDecryptData> | 是 | [] | 批量解密list，每次请求，报文条数不超过100条。 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | List<PeriodDecryptResult> | 否 | [] | 解密结果 |

---

## open.security.log.batch
**日志批量上传接口**

日志批量上传接口

- 请求方式: `POST`
- 版本: 1
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| method | String | 是 | order | 批量上传的日志方法名字标示，order、open、sql、login |
| data | String | 是 | "[{\"openId\":\"f198e29e9d8cea7e14bf57248554ed7a\",\"sellerId\":12324213,\"userIp\":\"103.107.217.224\",\"url\":\"https://open.kuaishou.com/\",\"orderIds\":[123456789, 123456789, 123456789, 123456789, 123456789],\"operation\":1,\"data\":\"{\\\"status\\\":0,\\\"startTime\\\":1616169600000,\\\"endTime\\\":1623945599999, \\\"limit\\\": 10}\",\"orderTotal\":5,\"time\":1624505288170}]" | 日志内容，字段结构对齐method对应接口的入参字段结构，每次最多100条记录，如果超过100条，请拆分成多条请求。 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | success | 返回码说明 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 14 | 参数为空 |
| 21 | 参数错误 |

---

## open.security.log.login
**登陆日志上传接口**

自建账号体系登陆日志上传接口

- 请求方式: `POST`
- 版本: 1
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| openId | String | 否 | f198e29e9d8cea7e14bf57248554ed7a | 商家在快手的唯一标识，在同一开发主体下唯一。优先使用openId字段，如没有改字段则使用sellerId字段，openId和sellerId不许均为空 |
| sellerId | Long | 否 | 12324213 | 商家id（主子账号共用同一个商家id，替换原有url中的shopId即sellerId） |
| userIp | String | 是 | 103.107.216.236 | 登陆用户IP地址，请注意要记录用户客户端的IP，不是记录ISV自身服务器的IP。 |
| loginResult | String | 是 | success | 登陆状态成功、失败 |
| loginMessage | String | 否 | Password incorrect  | 额外信息，如失败原因 |
| time | Long | 是 | 1624872830641 | 登陆操作时间，整型时间戳，精确到毫秒 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | success | 返回码说明 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 14 | 参数为空 |
| 21 | 参数错误 |

---

## open.security.log.open
**开放场景订单日志上传接口**

开放场景订单日志上传接口

- 请求方式: `POST`
- 版本: 1
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| openId | String | 否 | f198e29e9d8cea7e14bf57248554ed7a | 商家在快手的唯一标识，在同一开发主体下唯一。用户标示优先使用openId字段，如没有改字段则使用sellerId字段，openId和sellerId不许均为空 |
| sellerId | Long | 否 | 12324213 | 商家id（主子账号共用同一个商家id，替换原有url中的shopId即sellerId） |
| userId | String | 否 | 123456789ct | ISV自建开放平台场景，没有sellerId及其openId时需填充的字段且该字段需能定位到具体用户 |
| orderIds | List<Long> | 否 | [12345, 12345, 12345, 12345, 12345] | 用户操作订单Id，用英文逗号分隔，每次最多100条记录。如果超过100条，请拆分成多条请求。要求传入的订单Id为快手的原始单号。orderIds和data字段不许均为空。 |
| clientIp | String | 是 | 103.107.216.236 | 数据接收方IP地址，请注意要记录用户客户端的IP，不是记录ISV自身服务器的IP。 |
| data | String | 否 | {"status":0,"startTime":1616169600000,"endTime":1623945599999, "limit": 10}","orderTotal":5,"time":1624505288170} | 批量同步等涉及大批订单场景，orderIds字段可为空，将订单筛选条件填充到data字段中、订单总量填充到orderTotal字段中。orderIds和data字段不许均为空。 |
| orderTotal | Integer | 否 | 5 | 订单总数 |
| url | String | 是 | https://open.kwaixiaodian.com/ | 客户端请求url |
| sendToUrl | String | 是 | https://open.kwaixiaodian.com/ | 订单推送目的地URL |
| time | Long | 是 | 1624872830641 | 操作时间，整型时间戳，精确到毫秒 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | success | 返回码说明 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 14 | 参数为空 |
| 21 | 参数错误 |

---

## open.security.log.order
**订单访问日志上传接口**

订单访问日志上传接口

- 请求方式: `POST`
- 版本: 1
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| openId | String | 否 | f198e29e9d8cea7e14bf57248554ed7a | 商家在快手的唯一标识，在同一开发主体下唯一。用户标示优先使用openId字段，如没有该字段则使用sellerId字段。openId和sellerId不许均为空 |
| sellerId | Long | 否 | 12324213 | 商家id（主子账号共用同一个商家id，替换原有url中的shopId即sellerId） |
| url | String | 是 | https://open.kwaixiaodian.com/ | 用户操作URL。对于CS架构等没有url场景可以硬编码一个和贵司相关联的域名做替代。 |
| userIp | String | 是 | 103.107.216.236 | 用户IP地址，请注意要记录用户客户端的IP，不是记录ISV自身服务器的IP。 |
| orderIds | List<Long> | 否 | [123456789, 123456789, 123456789, 123456789, 123456789] | 用户操作订单Id，用英文逗号分隔，每次最多100条记录。如果超过100条，请拆分成多条请求。要求传入的订单Id为快手的原始单号。orderIds和data字段不许均为空。 |
| operation | Integer | 是 | 1 | 用户操作说明，该字段请参考当前页面的请求示例-JSON卡片内容或《开放平台日志接入规范》 - 订单操作类型说明表 |
| data | String | 否 | {\"status\":0,\"startTime\":1616169600000,\"endTime\":1623945599999, \"limit\": 10} | 订单导出、下载等涉及大批订单场景，orderIds字段可为空，将订单筛选条件填充到data字段中、订单总量填充到orderTotal字段中。orderIds和data字段不许均为空。 |
| orderTotal | Integer | 否 | 5 | 用户操作订单总量 |
| time | Long | 是 | 1624505288170 | 用户操作时间，整型时间戳，精确到毫秒 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 返回码描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 14 | 参数为空 |
| 21 | 参数错误 |

---

## open.security.log.sql
**数据库操作日志上传接口**

数据库操作日志上传接口

- 请求方式: `POST`
- 版本: 1
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| type | String | 是 | mysql | 数据库类型 |
| sql | String | 是 | select * from mysql.user | sql语句，仅需要记录由于用户前端操作所引发的数据库操作，尤其是针对订单操作，不需要记录后端逻辑自行产生的数据库操作。 |
| time | Long | 是 | 1624872830641 | 操作时间，整型时间戳，精确到毫秒 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | success | 返回码说明 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 14 | 参数为空 |
| 21 | 参数错误 |

---
