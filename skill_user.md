# 用户API

模块: `open.user.*`
接口数量: 3

---

## open.user.fans.check
**校验用户是否为粉丝**

校验openId所属的用户是否为当前授权方的粉丝

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_user`
- 授权角色: 达人

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| fromOpenId | String | 是 | 5b748c6f8ad7abcdefgh1234eba9e6b7 | 用户的openId，同一个用户在同一个开发者主体下返回的openId是一致的，可通过open.user.info.get获取 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | RELATION_SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | RELATION_SUCCESS | 错误信息 |
| data | Boolean | 否 | true | 用户是否关注商家 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1009 | [1009]请求参数错误，openId通过参数映射转换成userId时出现错误 |

---

## open.user.info.get
**获取用户公开信息**

获取用户公开信息

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_user,user_info`
- 授权角色: 用户

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| result | Integer | 否 | 1 | 返回码 |
| data | UserInfoData | 否 | {} | 商家信息 |

---

## open.user.seller.get
**获取商家信息**

获取商家信息api

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_user`
- 授权角色: 商家

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| result | Integer | 否 | 1 | 返回码 |
| data | GetSellerInfoResponseParam | 否 | {} | 商家信息 |

---
