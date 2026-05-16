# 快递API

模块: `open.express.*`
接口数量: 9

---

## open.express.custom.tempate.list.query
**获取自定义区模板列表**

获取自定义区模板列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_logistics`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| standardTemplateCode | String | 否 | ST1000 | 标准模板code |
| type | Integer | 是 | 1 | 查询类型，（1：商家自定义模板；2：ISV预设自定义模板；3：商家+ISV全部自定义模板） |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| data | List<TemplateCustomDTO> | 否 | [] | 响应结果 |
| result | Integer | 否 | 1 | 响应结果 |
| error_msg | String | 否 | success | 错误描述 |

---

## open.express.ebill.append
**追加电子面单子单**

追加电子面单(暂时只支持顺丰)

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_logistics`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| parentWaybillCode | String | 是 | 1212312 | 母电子面单号 |
| expressCompanyCode | String | 是 | SF | 物流公司编码 |
| addPackageQuantity | Integer | 是 | 2 | 新增加子面单个数（大于0） |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| data | List<GetEbillOrderDTO> | 否 | [{}] | 新增子单返回结果列表 |
| result | Integer | 否 | 1 | 错误码 |
| error_msg | String | 否 | success | 错误信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 51012 | 该单状态不支持拆单 |
| 70005 | 订单已生成路由不能申请子单 |

---

## open.express.ebill.cancel
**取消电子面单号**

用于商家/ISV取消快手电子面单号场景

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_logistics`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| expressCompanyCode | String | 是 | SF，运单号所属的快递公司 | 快递公司编码 |
| waybillCode | String | 是 | SF867889 | 运单号 |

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
| 1001 | 请求量太大 |
| 20000 | 订单已取件 |
| 30015 | 不存在订购成功的记录 |
| 30057 | 更新电子面单为取消状态失败 |
| 40003 | 发货地址对应的电子面单订购单已取消 |
| 40015 | 轨迹订购记录ID为空 |
| 51011 | 订单状态为揽货失败 |
| 54002 | 不支持的物流公司类型 |
| 54008 | 物流公司编码为空 |
| 54036 | 电子面单号为空 |
| 54038 | 查询电子面单不存在 |
| 54042 | 无权限取消当前电子面单 |
| 54043 | 电子面单已使用 |
| 54045 | 只允许母单号取消电子面单 |
| 70004 | 重复请求 |

---

## open.express.ebill.get
**获取电子面单号**

用于获取快手电子面单号，支持使用快手订单收货地址密文取号，支持批量取号（一次最多取10个）

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_logistics`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| getEbillOrderRequest | List<GetEbillOrderRequest> | 是 | [{}] | 电子面单取号请求列表 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| data | List<GetEbillOrderResponse> | 否 | [{}] | 当result=1时候，返回电子面单取号结果列表 |
| result | Integer | 否 | 1 | 返回码：1成功,否则返回错误码 |
| error_msg | String | 否 | success | 错误信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1001 | 请求量太大 |
| 1003 | 系统异常 |
| 30007 | 电子面单账户余额不足 |
| 30008 | 收货地址超区 |
| 30015 | 不存在订购成功的记录 |
| 30036 | 发件人信息为空或信息不规范 |
| 30037 | 收件人信息为空或信息不规范 |
| 30038 | 发件地址信息为空或信息不规范 |
| 30039 | 收件地址信息为空或信息不规范 |
| 30053 | 扣减电子面单账户余额失败 |
| 30055 | 电子面单账户信息不存在 |
| 40002 | 发货地址对应的电子面单订购记录不存在 |
| 40019 | 丰网速运因业务调整，目前已暂停取号发件服务 |
| 40026 | 物流公司返回分拣信息为空 |
| 53009 | 物流产品不存在 |
| 53013 | 增值服务订购记录不存在 |
| 54002 | 不支持的物流公司类型 |
| 54004 | 商家编码为空 |
| 54005 | 电子面单取号请求参数列表为空 |
| 54007 | 商家名称为空 |
| 54008 | 物流公司编码为空 |
| 54009 | 交易订单号为空 |
| 54013 | 网点编码为空 |
| 54014 | 网点名称为空 |
| 54017 | 客户编码为空 |
| 54020 | 同一个请求中商家编码要一致 |
| 54023 | 同一次请求中子请求的订单号和包裹单号不能重复 |
| 54034 | 包裹总数量不能小于0 |
| 54049 | 商品列表不能为空 |
| 54050 | 商品名称不能为空 |
| 54058 | 支付方式非法 |
| 55002 | 交易订单备注长度超过512个字符 |
| 55006 | 收件人姓名超过128个字符 |
| 55008 | 收件人电话号码超过100个字符 |
| 55009 | 发货方式非法 |
| 55012 | 取号失败，因收件人手机信息不合规，请改正后再重新操作即可 |
| 55013 | 取号失败，因无法被解密，请联系ISV排查处理 |
| 57065 | 地址标准化检查未通过 |

---

## open.express.ebill.update
**更新电子面单信息**

根据物流运单或更新电子面单信息

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_logistics`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| goodsDescription | String | 否 | 服装、家具 | 大件快递货品描述 |
| packagingDescription | String | 否 | 3纸1木 | 大件快递的包装信息 |
| totalPackageLength | Double | 否 | 0.3 | 包裹总长度（单位cm） |
| itemList | List<ItemDTO> | 否 | [{}] | 商品信息列表 |
| extData | String | 否 | key1:value1;key2:value2; | 面单扩展信息 |
| receiverContract | Contract | 否 | {} | 收货人联系方式 |
| senderContract | Contract | 否 | {} | 发货人联系方式 |
| expressCompanyCode | String | 是 | SF | 快递公司编码（不允许修改，见：https://open.kwaixiaodian.com/solution/detail?pageSign=be565dfc5ca82ebb4683bc208f7929051642596657058#section-6） |
| totalPackageWidth | Double | 否 | 1.3 | 包裹总宽度(cm) |
| totalPackageWeight | Double | 否 | 3.5 | 包裹总重量(g) |
| tradeOrderRemark | String | 否 | 上班时间送 | 订单备注信息(最多128字符) |
| totalPackageVolume | Double | 否 | 2.1 | 包裹总体积（立方厘米） |
| totalPackageHeight | Double | 否 | 2.4 | 包裹总高度（cm） |
| receiverAddress | AddressDTO | 否 | {} | 收货人地址信息 |
| waybillCode | String | 是 | SF8876789 | 物流运单号（不允许修改） |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_msg | String | 否 | success | 子返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| data | List<GetEbillOrderDTO> | 否 | [{}] | 面单信息 |
| error_msg | String | 否 | success | 错误信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1001 | 系统异常 |
| 20000 | 订单已取消 |
| 20010 | 该地址已超区 |
| 30008 | 收货地址超区 |
| 30039 | 收件地址信息为空或信息不规范 |
| 40015 | 轨迹订购记录ID为空 |
| 54002 | 不支持的物流公司类型 |
| 54038 | 查询电子面单不存在 |
| 54047 | 当前状态的电子面单不允许更新 |
| 54048 | 无权限更新当前电子面单 |
| 55002 | 交易订单备注长度超过512个字符 |
| 55006 | 收件人姓名超过128个字符 |
| 55008 | 收件人电话号码超过100个字符 |
| 55011 | 收件人手机号格式非法 |
| 57067 | 取号失败 |

---

## open.express.printer.element.query
**获取自定义模板打印项列表**

获取自定义区模板列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_logistics`
- 授权角色: 商家

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| data | List<TemplateItemDTO> | 否 | [] | 打印项列表 |
| result | Integer | 否 | 1 | 响应code |
| error_msg | String | 否 | success | 错误描述 |

---

## open.express.reachable.query
**查询快递地址是否可达**

查询快递地址是否可达
支持的地址类型：
0、发货地址+收货地址
1、发货地址
2、收货地址

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_logistics`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| reachableRequests | List<QueryRoutingReachableRequest> | 是 | [{}] | 请求列表（单次请求个数小于10） |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| data | List<QueryRoutingReachableResponse> | 否 | [{}] | 可达结果列表 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1001 | 系统异常 |
| 40026 | 物流公司返回分拣信息为空 |
| 54031 | 快递公司[ZTOKY]暂不支持使用电子面单 |
| 700003 | 解密失败 |

---

## open.express.standard.template.list.get
**获取所有标准电子面单模板**

获取所有标准电子面单模板

- 请求方式: `POST`
- 版本: 1
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| expressCompanyCode | String | 否 | SF | 公司编码 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | List<TemplateDTO> | 否 | [{}] | 模板信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1001 | 请求量太大 |

---

## open.express.subscribe.query
**查询与物流商的订购和使用信息**

查询授权商家和物流商的订购关系以及面单使用情况

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_logistics`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| expressCompanyCode | String | 否 | SF | 公司编码 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | List<SubscribeDTO> | 否 | [{}] | 订阅详情 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1001 | 请求量太大 |

---
