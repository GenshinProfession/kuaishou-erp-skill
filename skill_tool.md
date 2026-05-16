# 工具API

模块: `open.tool.*`
接口数量: 1

---

## open.tool.whiteip.list.add
**新增应用ip白名单**

新增应用ip白名单

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_user`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| whiteListIPS | List<WhiteIP> | 是 | [] | 白名单集合 |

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
