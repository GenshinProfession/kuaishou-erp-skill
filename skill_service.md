# 服务市场API

模块: `open.service.*`
接口数量: 3

---

## open.service.market.buyer.service.info
**获取买家服务关系**

获取买家服务关系

- 请求方式: `GET`
- 版本: 1
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| buyerOpenId | String | 是 | 1234abcd | 买家openId |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| data | BuyerServiceInfo | 否 | {} | 买家服务关系信息 |
| message | String | 否 | SUCCESS | 返回码描述 |
| error_msg | String | 否 | success | 错误信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1001 | 缺少参数：buyerOpenId |
| 100003 | 解析openId失败 |

---

## open.service.market.order.detail
**获取服务市场订单详情**

获取服务市场订单详情

- 请求方式: `GET`
- 版本: 1
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| oid | Long | 是 | 123456789 | 订单id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| message | String | 否 | SUCCESS | 返回码描述 |
| data | ServiceMarketOrderInfo | 否 | {} | 订单信息 |
| error_msg | String | 否 | success | 错误信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 401 | 没有权限获取该订单详情 |
| 1001 | 缺少参数或参数不合法 |
| 1002 | 数据不存在 |

---

## open.service.market.order.list
**获取服务市场订单列表**

获取服务市场订单列表

- 请求方式: `GET`
- 版本: 1
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| startTime | Long | 是 | 1612627200000 | 开始时间 |
| endTime | Long | 是 | 1612713599000 | 结束时间 |
| queryType | Integer | 是 | 1 | 查询类型，1按创建时间查询，2按支付时间查询 |
| status | Integer | 否 | 10 | 订单状态，10待付款，30已付款，80已关闭 |
| pageSize | Integer | 是 | 100 | 每页数量，不大于100 |
| pageNum | Integer | 是 | 1 | 页码 |
| buyerOpenId | String | 否 | 1234 | 买家openId |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 业务返回码，1为成功 |
| message | String | 否 | SUCCESS | 业务返回码说明 |
| data | ServiceMarketOrderListData | 否 | {} | 订单列表 |
| error_msg | String | 否 | success | 错误信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1001 | 缺少参数或参数不合法 |
| 100003 | 解析openId失败 |

---
