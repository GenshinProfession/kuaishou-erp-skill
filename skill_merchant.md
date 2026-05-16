# 商家会员API

模块: `open.merchant.*`
接口数量: 4

---

## open.merchant.member.batch.update.basic
**更新会员基础信息**

更新会员基础信息

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_shop,user_info,merchant_user`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| memberChangeInfo | List<MerchantMemberInfo> | 否 | [] | 更新会员信息入参 |
| sellerId | Long | 否 | 23834923834 | 商家id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| code | String | 否 | S-2197110-1234 | 业务错误码 |
| data | List<UpdateResultInfo> | 否 | [] | 更新结果 |

---

## open.merchant.member.batch.update.level
**更新会员等级**

更新会员等级

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_shop,user_info,merchant_user`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| levelChangeInfo | List<MemberLevelChangeInfo> | 否 | [] | 更新等级请求入参 |
| sellerId | Long | 否 | 39390378489 | 商家id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| code | String | 否 | S-2197110-1234 | 业务错误码 |
| data | List<UpdateResultInfo> | 否 | [] | 更新结果 |

---

## open.merchant.member.batch.update.point
**更新会员积分**

更新会员积分

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_shop,user_info,merchant_user`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| pointChangeInfo | List<MemberPointChangeInfo> | 否 | [] | 积分更新入参 |
| sellerId | Long | 否 | 93829354 | 商家id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| code | String | 否 | S-2197110-1234 | 业务错误码 |
| data | List<UpdateResultInfo> | 否 | [] | 更新结果 |

---

## open.merchant.member.get.member.info
**获取会员信息**

获取会员信息

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `user_info,merchant_user,merchant_shop`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| sellerId | Long | 否 | 23394030 | 商家id |
| getMemberConnectionInfo | List<GetMerchantMemberConnectionInfo> | 否 | [] | 获取的会员入参列表 |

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
| data | List<MerchantMemberInfo> | 否 | [] | 会员信息列表 |

---
