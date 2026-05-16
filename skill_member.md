# 电商商家运营赋能-商家服务API

模块: `open.member.*`
接口数量: 1

---

## open.member.get.member.info
**【会员通商家】批量获取会员信息**

【会员通商家】批量获取会员信息

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `user_info`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| getMemberInfo | List<GetMerchantMemberConnectionInfo> | 是 | [] | 获取会员信息请求入参 |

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
| data | List<MemberInfo> | 否 | [] | 会员信息列表 |

---
