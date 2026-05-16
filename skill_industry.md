# 行业API

模块: `open.industry.*`
接口数量: 4

---

## open.industry.trade.in.sync.spu.info
**外部同步spu信息接口**

用于外部同步增量spu信息

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_industry`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| skuInfoList | List<SyncOutSpuInfo> | 否 | [] | sku信息列表 |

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

## open.industry.virtual.order.decrypt
**批量解密虚拟订单**

仅用于解密虚拟发货订单密文数据为明文

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| decryptList | List<DecryptParam> | 否 | [] | 解密参数 |
| orderId | Long | 否 | 2235400000001724 | 快手订单号 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | List<DecryptResult> | 否 | [] | 解密结果 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 订单查询失败 |
| 1034 | 请求方式不合法 |
| 2076 | 密文解密失败 |

---

## open.industry.virtual.order.detail
**查询虚拟订单详情**

查询虚拟订单详情信息

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| orderId | Long | 是 | 20210987654327 | 快手订单号 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | IndustrVirutalOrderDetail | 否 | {} | 订单详情 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 不是号卡或虚拟类目订单，不支持查询 |

---

## open.industry.virtual.order.review
**审核虚拟订单**

商家回传订单审核结果

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| reviewCode | Integer | 否 | 200001 | 审核错误码 |
| orderId | Long | 否 | 2235400000001724 | 订单id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 订单查询失败 |
| 2075 | 订单关闭失败 |
| 4013071 | 仅支持「待发货」状态关单，当前状态「待付款」 |
| 4013072 | 存在退款单 |

---
