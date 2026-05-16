# 客服API

模块: `open.cs.*`
接口数量: 4

---

## open.cs.logistics.session.close
**物流会话关闭**

物流会话关闭

- 请求方式: `POST`
- 版本: 1
- 授权角色: 厂家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| ksSessionId | String | 否 | 1 | 快手会话ID |
| sessionId | String | 否 | 1 | 物流公司会话ID |
| closeType | Integer | 否 | 1 | 关闭类型 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| result | Integer | 否 | 1 | 错误码 |
| errorMsg | String | 否 | "" | 错误描述 |

---

## open.cs.logistics.session.create.callback
**物流会话创建回调**

物流会话创建回调

- 请求方式: `POST`
- 版本: 1
- 授权角色: 厂家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| assistantId | String | 否 | 1 | 客服工号 |
| ksSessionId | String | 否 | 1 | 快手会话ID |
| sessionId | String | 否 | 1 | 物流公司会话ID |
| sessionType | Integer | 否 | 1 | 会话分配结果类型 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| result | Integer | 否 | 1 | 错误码 |
| errorMsg | String | 否 | "" | 错误描述 |

---

## open.cs.logistics.session.message.pull
**物流会话消息拉取**

物流会话消息拉取

- 请求方式: `POST`
- 版本: 1
- 授权角色: 厂家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| ksSessionId | String | 否 | 1 | 快手会话ID |
| sessionId | String | 否 | 1 | 物流公司会话ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| result | Integer | 否 | 1 | 错误码 |
| messageList | List<MessageInfo> | 否 | [] | 消息 |
| errorMsg | String | 否 | "" | 错误描述 |

---

## open.cs.logistics.session.message.send
**物流会话消息发送**

物流会话消息发送

- 请求方式: `POST`
- 版本: 1
- 授权角色: 厂家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| img | String | 否 | http:// | 图片 |
| contentType | Long | 否 | 1 | 消息类型 |
| ksSessionId | String | 否 | 1 | 快手会话ID |
| sessionId | String | 否 | 1 | 物流公司会话ID |
| text | String | 否 | 测试 | 文本 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| result | Integer | 否 | 1 | 错误码 |
| errorMsg | String | 否 | "" | 错误描述 |

---
