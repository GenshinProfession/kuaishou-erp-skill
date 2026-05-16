# 电商直播API

模块: `open.live.*`
接口数量: 4

---

## open.live.shop.item.check.oncar
**商品是否在小黄车**

判断商品当前是否在主播直播间挂车

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_shoplive`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 238783 | 需要判断的商品id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | CheckResult | 否 | {"liveCarItem":true} | 判断结果 |

---

## open.live.shop.seller.real.uv
**查询主播直播间的实时UV**

查询当前主播直播间的实时UV

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_shoplive`
- 授权角色: 商家

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | Data | 否 | {"realWatchUv": 1} | 返回数据 |

---

## open.live.shop.user.car.action
**用户是否点击和加购小黄车**

判断用户是否在当前主播的直播间点击和加购了小黄车

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_shoplive`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| userOpenId | String | 是 | 123 | 用户id |
| actionScene | List<Integer> | 是 | [1,2] | 1:用户是否点击小黄车 2:用户是否加购小黄车 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | DataRes | 否 | {"1":true,"2": false} | 1:用户点击小黄车 2:用户加购小黄车 |

---

## open.live.shop.watch.time.match
**用户观看时长是否符合阈值**

判断用户在当前主播的直播间观看时长是否达到了传入的时长阈值，非实时获取，每20s获取一次时长，因此误差值在0s-20s之间

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_shoplive`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| userOpenId | String | 是 | 123 | 用户id |
| threshold | Long | 是 | 1 | 阈值(单位:秒) |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | Result | 否 | {"match": true} | 是否达到阈值 |

---
