# 店铺API

模块: `open.score.*`
接口数量: 6

---

## open.score.master.get
**获取带货口碑分信息**

获取带货口碑分信息，包括总分和多维度分

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_user,merchant_shop`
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
| data | MasterScoreInfoData | 否 | {} | 结果 |

---

## open.score.shop.get
**获取店铺体验分信息**

获取店铺体验分信息，包括总分和多维度分

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_user,merchant_shop`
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
| data | KwaishopScoreInfoData | 否 | {} | 结果数据 |

---

## open.shop.brand.page.get
**获取店铺授权品牌列表**

1.获取用户对应的店铺已经授权的品牌资质，当返回状态为无效，表示该品牌资质已过期
2.在店铺下找不到品牌，请确认该品牌资质是否已经审核通过，商家查询入口-[品牌申报查询@https://s.kwaixiaodian.com/zone/goods/brand/list]

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_shop,user_info`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| pageNum | Integer | 是 | 1 | 页码，首页为1 |
| pageSize | Integer | 是 | 20 | 单页请求数据量大小，最大为50 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | 操作成功 | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1：成功 |
| error_msg | String | 否 | 操作成功 | 返回错误信息 |
| data | AuthBrandDtoList | 否 | {} | 用户授权品牌资质列表数据 |

---

## open.shop.enterprise.qualificaiton.exist
**校验店铺资质**

1.用于校验店铺社会信用码是否存在并且和授权商家一致
2.仅用于校验商家和社会信用码资质在平台是否经过验证，店铺经营状态请使用[open.shop.info.get（获取店铺信息API）@https://open.kwaixiaodian.com/zone/docs/api?name=open.shop.info.get&version=1]

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_shop,merchant_user`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| metaDataInfo | Map | 是 | {"creditCode":"12334"} | map的key默认传creditCode，value传社会统一信用码，社会信用码不传只会校验用户是不是有资质，不会与社会统一信用码比对 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | CheckUserHasQualificationData | 否 | {"exist": true} | 校验结果 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 参数有误 |
| 11 | 服务异常 |

---

## open.shop.info.get
**获取店铺名称和类型**

获取当前用户的店铺信息，包括店铺名称和店铺类型

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_user,merchant_shop`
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
| data | ShopInfo | 否 | {} | 店铺信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 11 | 系统错误 |
| 63570501 | 当前用户非商家，无法获取店铺信息 |

---

## open.shop.poi.getPoiDetailByOuterPoi
**获取门店poi详情**

通过图商poi获取快手poi详情

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_shop`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| outerPoiId | String | 是 | 8038106039617920847 | 图商poiId |
| source | Integer | 是 | 1 | 图商来源：1-高德 2-百度 3-腾讯 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | PoiDetailVO | 否 | {} | poi详情 |

---
