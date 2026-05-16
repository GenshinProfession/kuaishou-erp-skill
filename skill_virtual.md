# 虚拟API

模块: `open.virtual.*`
接口数量: 4

---

## integration.virtual.topup.mobile.order.callback
**话费充值回调**

回调话费充值结果

- 请求方式: `POST`
- 版本: 1
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| orderId | String | 是 | 54321 | 订单id |
| status | String | 是 | SUCCESS | 充值状态 |
| bizType | String | 是 | 10 | 10-快充，20-慢充 |
| failCode | String | 否 | 4013021 | 充值失败的错误码，详见对接文档 |
| failMsg | String | 否 | 携号转网无法充值 | 充值失败的错误信息 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | 参数错误 | 子返回信息 |
| result | Integer | 否 | 1 | 1-成功，其它失败 |
| error_msg | String | 否 | 参数错误 | 错误信息 |

---

## open.virtual.eticket.checkavailable
**查询电子凭证校验结果**

检查电子凭证是否有效

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| buyerId | Long | 否 | 211 | 买家编号 |
| eticketType | String | 是 | 22 | 电子凭证类型 |
| etickets | List<AvailableEticket> | 是 | [] | 电子凭证列表 |
| orderId | Long | 否 | 1 | 订单编号 |
| sellerId | Long | 是 | 211 | 卖家编号 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | 1 | 子返回信息 |
| etickets | List<AvailableEticketDetail> | 否 | [] | 电子凭证校验结果 |
| result | Integer | 否 | 1 | 是否成功 |
| error_msg | String | 否 | 1 | 错误信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 3009 | 电子凭证核销时，可用数量和平台不一致，其中一部分券不可用 |

---

## open.virtual.integration.virtual.game.midas.token.query
**腾讯游戏米大师token获取**

腾讯游戏米大师token获取

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order,merchant_industry`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| anchorId | String | 否 | 主播id | 主播id |
| itemId | String | 否 | 商品id | 商品ID，非必传 |
| gameInfo | GameInfo | 是 | {} | 游戏信息 |
| platform | String | 是 | 游戏平台 | kpf |
| openId | String | 否 | 小程序openid | 小程序openid |
| productName | String | 否 | kpn | kpn |
| midasEnv | String | 否 | 环境信息 | 环境 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| result | Integer | 否 | 1 | 1成功 |
| errorMsg | String | 否 | 错误信息 | 错误描述 |
| token | String | 否 | token | token |

---

## open.virtual.integration.virtual.third.order.sync
**虚拟三方订单同步接口**

虚拟三方订单同步接口

- 请求方式: `POST`
- 版本: 1
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| ext | ExtOrderInfo | 否 | {} | 扩展信息 |
| outerOrderId | String | 否 | 1 | 外部订单 |
| platDscntFee | Long | 否 | 1 | 平台优惠订单 |
| mchDscntFee | Long | 否 | 1 | 商户优惠金额 |
| payAmt | Long | 否 | 90 | 支付金额 |
| expressFee | Long | 否 | 1 | 运费 |
| itemId | Long | 否 | 1 | 商品id |
| itemPrice | Long | 否 | 1 | 商品价格 |
| skuId | Long | 否 | 1 | skuid |
| source | String | 否 | 1 | 源 |
| orderTime | Long | 否 | 1 | 订单时间 |
| itemNum | Integer | 否 | 1 | 数量 |
| outerMainOrderId | String | 否 | 1 | 外部主订单号 |
| payTime | Long | 否 | 1 | 支付时间 |
| orderStatus | Integer | 否 | 1 | 订单状态 |
| skuTitle | String | 否 | 1 | 标题 |
| itemTitle | String | 否 | 1 | 标题 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| errorMsg | String | 否 | 错误信息 | 错误信息 |

---
