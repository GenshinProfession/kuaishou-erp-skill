# 供应链API

模块: `open.scm.*`
接口数量: 16

---

## open.scm.inventory.adjust
**调整货品库存**

货主调用该接口调整货品库存

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_scm`
- 授权角色: 货主

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| wareOutCode | String | 是 | 772776607 | 货品外部编码 |
| idempotentId | String | 是 | 2312312 | 幂等键 |
| warehouseOutCode | String | 是 | outCode | 外部仓库编码 |
| operationType | String | 是 | INCREASE/DEDUCTION | 调整方向（增加/减少） |
| adjustQuantity | Long | 是 | 100 | 调整数量。如果库存不足，就回返回实际变更的值 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| adjust_quantity | Long | 否 | 1111 | 实际变更数量 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1015 | 幂等键已被使用 |
| 500001 | 当前货品有活动锁定库存，不能操作变更 |

---

## open.scm.inventory.detail
**查询货品库存**

货主调用该接口查询货品库存1111

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_scm`
- 授权角色: 货主

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| wareOutCode | String | 是 | 772776607 | 外部货品编码 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Long | 否 | 1 | 错误码，1成功 |
| errMsg | String | 否 | success | 错误描述 |
| data | InventoryDetailResult | 否 | {} | 库存详情 |
| error_msg | String | 否 | success | 错误描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1007 | 货品库存信息不存在 |

---

## open.scm.inventory.disable
**库存禁用**

库存禁用

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_scm`
- 授权角色: 货主

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| wareOutCode | String | 是 | M1000000 | 外部货品编码 |
| warehouseOutCode | String | 是 | outCode111111 | 外部仓库编码 |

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
| 1016 | 当前仓内货品库存不为0 |

---

## open.scm.quality.single.bind
**绑定运单号**

绑定订单号和运单号

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_scm`
- 授权角色: 货主

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| orderId | String | 是 | 111112222 | 订单号 |
| expressNo | String | 是 | 8789787868 | 出库运单号（物流单号） |
| expressCode | String | 是 | ZTO | 物流公司编码 ZTO |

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

## open.scm.ware.add
**添加货品**

添加货品

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_scm`
- 授权角色: 货主

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| wareVolume | Long | 否 | 1 | 货品体积，单位立方厘米，不超过10位数 |
| wareName | String | 是 | 可乐 | 货品名称 |
| wareHeight | Long | 否 | 1 | 货品高度，单位厘米，不超过6位数 |
| wareWidth | Long | 否 | 1 | 货品宽度，单位厘米，不超过6位数 |
| wareOutCode | String | 是 | M1000000 | 外部编码 |
| ownerSourceName | String | 否 | 小米集团 | 源头供货商名称 |
| wareLength | Long | 否 | 11 | 货品长度，单位厘米，不超过6位 |
| ownerSourceTypeEnum | String | 是 | BRAND_DIRECT_SUPPLY | 源头供货商类型，枚举值：1、工厂采购 MANUFACTORY_PURCHASE，2、品牌直供BRAND_DIRECT_SUPPLY，3、品牌经销BRAND_DEAL |
| barcode | String | 是 | 11111 | 条形码 |
| wareWeight | Long | 否 | 1 | 货品重量，单位克，不超过10位 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | String | 否 | warecode123 | 货品ID（编码） |

---

## open.scm.ware.delete
**禁用货品**

禁用货品

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_scm`
- 授权角色: 货主

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| wareOutCode | String | 是 | 10000 | 外部货品编码 |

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
| 1016 | 该货品的可用库存不为0，请先把库存调整为0再删除 |

---

## open.scm.ware.info
**查询货品详情**

根据外部编码查询货品详情

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_scm`
- 授权角色: 货主

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| wareOutCode | String | 是 | M100000 | 外部编码 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | WareDTO | 否 | {} | 货品列表 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1005 | 货品不存在 |

---

## open.scm.ware.list
**查询货品列表**

查询货品列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_scm`
- 授权角色: 货主

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| size | Long | 是 | 10 | 每页大小， 最大100 |
| page | Long | 是 | 0 | 第几页， 最大100 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | WareListResult | 否 | {} | 结果数据 |

---

## open.scm.ware.update
**更新货品**

根据外部编码更新货品

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_scm`
- 授权角色: 货主

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| wareVolume | Long | 否 | 1 | 货品体积，单位立方厘米，不超过10位数 |
| wareName | String | 是 | 可乐 | 货品名称 |
| wareHeight | Long | 否 | 1 | 货品高度，单位厘米，不超过6位数 |
| wareWidth | Long | 否 | 1 | 货品宽度，单位厘米，不超过6位数 |
| wareOutCode | String | 是 | M1000000 | 外部仓库编码 |
| ownerSourceName | String | 否 | 11111 | 源头供货商名称 |
| wareLength | Long | 否 | 11 | 货品长度，单位厘米，不超过6位数 |
| ownerSourceTypeEnum | String | 是 | 111 | 源头供货商类型，枚举值：1、工厂采购 MANUFACTORY_PURCHASE，2、品牌直供BRAND_DIRECT_SUPPLY，3、品牌经销BRAND_DEAL |
| barcode | String | 是 | 11111 | 条形码 |
| wareWeight | Long | 否 | 111111 | 货品重量，，单位厘米，不超过6位数 |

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

## open.scm.warehouse.add
**添加仓库**

添加仓库

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_scm`
- 授权角色: 货主

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| contactName | String | 是 | 陈某 | 联系人，命名规则需满足^[a-zA-Z一-龥]+$ |
| address | String | 是 | 天堂软件园 | 地址 |
| areaCode | String | 是 | 150524 | 区域编码，三级地址编码 |
| townCode | String | 否 | 15052401 | 街道编码，四级地址编码（使用前请联系平台开通四级地址服务） |
| name | String | 是 | 天津龙头仓 | 仓库名称，命名规则需满足^[a-zA-Z0-9_\-一-龥]+$ |
| postcode | String | 否 | 310000 | 邮编，命名规则需满足[1-9]\d{5} |
| alias | String | 是 | 主仓 | 仓库别名，命名规则需满足^[a-zA-Z0-9_\-一-龥]+$ |
| outCode | String | 是 | 1100000 | 外部编码，命名规则需满足^[a-zA-Z0-9_\-]+$ |
| contactTel | String | 是 | 13100000000 | 联系人电话，命名规则需满足 (\+\d+)?(\d{3,4}\-?)?\d{7,8}$ |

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
| 1007 | 存在重复数据 |

---

## open.scm.warehouse.delete
**禁用仓库**

禁用仓库

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_scm`
- 授权角色: 货主

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| outCode | String | 是 | 1100000 | 外部编码，命名规则需满足^[a-zA-Z0-9_\-]+$ |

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
| 10012 | 仓内货品还有库存 |

---

## open.scm.warehouse.info
**查询仓库详情**

根据外部编码查询仓库详情

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_scm`
- 授权角色: 货主

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| outCode | String | 否 | W10000 | 外部仓库编码，两个编码必传一个 |
| code | String | 否 | W100 | 快手仓库编码，两个编码必传一个 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | WarehouseDetail | 否 | {} | 返回数据 |

---

## open.scm.warehouse.query
**查询仓库列表**

查询仓库列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_scm`
- 授权角色: 货主

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| size | Long | 是 | 10 | 每一页的数量，默认10,最大100 |
| page | Long | 是 | 0 | 当前页，默认0，最大100 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | WarehouseDetailResult | 否 | {} | 仓库详情列表 |

---

## open.scm.warehouse.saleScopeTemplate.info
**查询仓库覆盖范围**

根据外部编码查询仓库覆盖范围

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_scm`
- 授权角色: 货主

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| outCode | String | 是 | W100000 | 外部仓库编码 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | List<AddressDTO> | 否 | [] | 地址列表 |

---

## open.scm.warehouse.saleScopeTemplate.operation
**设置仓库覆盖范围**

设置仓库覆盖范围

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_scm`
- 授权角色: 货主

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| addressList | List<AddressDTO> | 是 | [] | 地址列表,每个地址，省市区只能有一个。设置省编码时， 会覆盖省下面的市和区。设置市编码同理。 |
| outCode | String | 是 | 1100000 | 外部仓库编码 |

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
| 1000 | 参数非法 |

---

## open.scm.warehouse.update
**更新仓库**

根据仓库外部编码更新仓库

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_scm`
- 授权角色: 货主

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| contactName | String | 是 | 陈某 | 联系人，命名规则需满足^[a-zA-Z一-龥]+$ |
| address | String | 是 | 天堂软件园 | 地址 |
| areaCode | String | 是 | 150524 | 区域编码，三级地址编码 |
| name | String | 是 | 天津龙头仓 | 仓库名称，命名规则需满足^[a-zA-Z0-9_\-一-龥]+$ |
| postcode | String | 否 | 310000 | 邮编邮编，命名规则需满足[1-9]\d{5} |
| alias | String | 是 | 主仓 | 仓库别名，命名规则需满足^[a-zA-Z0-9_\-一-龥]+$ |
| outCode | String | 是 | 1100000 | 外部编码，命名规则需满足^[a-zA-Z0-9_\-]+$ |
| contactTel | String | 是 | 13100000000 | 联系人电话，命名规则需满足 (\+\d+)?(\d{3,4}\-?)?\d{7,8}$ |
| townCode | String | 否 | 15052401 | 街道编码，四级地址编码（使用前请联系平台开通四级地址服务） |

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
