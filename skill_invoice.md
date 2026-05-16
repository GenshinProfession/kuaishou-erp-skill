# 发票API

模块: `open.invoice.*`
接口数量: 2

---

## open.invoice.amount.get
**查询商家开票金额**

查询商家开票金额

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_invoice`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| fromType | String | 是 | 1 | 1 商家 2 平台 3 达人 4 团长 |
| toType | String | 否 | 2 | 1 商家 2 用户 3 平台 4 达人 5 团长 |
| toId | Long | 否 | 1000001 | 开票对象 |
| orderId | Long | 是 | 2000001 | 订单ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| result | Integer | 否 | 1 | 结果码 |
| errorMsg | String | 否 | 200 | 结果信息 |
| queryInvoiceAmountResponseData | QueryInvoiceAmountResponseData | 否 | {} | [] |

---

## open.invoice.subsidy.audit.info
**国补消费者发票信息查询新接口**

国补消费者发票信息查询最新接口，可直接获取明文，无需调用解密接口

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_invoice,merchant_funds,merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| oid | String | 是 | 202502110040228 | 快手订单号 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| code | String | 否 | S-2197110-1234 | 业务错误码 |
| error_msg | String | 否 | success | 错误信息 |
| data | OpenInvoiceInfo | 否 | {} | 国补消费者开票信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1 | 成功 |
| 990005 | 订单不存在 |
| 990004 | 不支持交易失败订单查看审计信息 |
| 990019 | 用户信息不匹配 |
| 990040 | 暂无权限查看 |
| 100011 | 系统异常 |
| 80003 | 数据校验异常 |

---
