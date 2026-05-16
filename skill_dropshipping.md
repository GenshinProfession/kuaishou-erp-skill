# 代发API

模块: `open.dropshipping.*`
接口数量: 16

---

## open.dropshipping.ebill.batch.get
**代发订单电子面单批量取号**

代发订单电子面单批量取号（最多10个）

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_dropshipping`
- 授权角色: 厂家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| dsOrderGetReq | List<DsOrderGetRequest> | 是 | [] | 请求列表 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| dsOrderGetResp | List<DsOrderGetResponse> | 否 | [] | 响应列表 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1000 | userCode非法 |
| 1001 | 请求量太大 |
| 30007 | 电子面单账户余额不足 |
| 30008 | 收货地址超区 |
| 30015 | 不存在订购成功的记录 |
| 30038 | 发件地址信息为空或信息不规范 |
| 30053 | 扣减电子面单账户余额失败 |
| 30055 | 电子面单账户信息不存在 |
| 40002 | 发货地址对应的电子面单订购记录不存在 |
| 53013 | 增值服务订购记录不存在 |
| 54002 | 不支持的物流公司类型 |
| 54008 | 物流公司编码为空 |
| 54014 | 网点名称为空 |
| 54049 | 商品列表不能为空 |
| 55012 | 取号失败 |
| 90130 | 当前订单无法进行该操作 |
| 90136 | 代发订单只能厂家查询 |
| 90137 | 厂家与商家不存在绑定关系 |
| 90142 | 代发订单不存在或已经取消分配 |
| 90144 | 代发订单不属于该厂家，无权操作 |

---

## open.dropshipping.ebill.cancel
**代发订单电子面单取消**

代发订单电子面单取消

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_dropshipping`
- 授权角色: 厂家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| waybillCode | String | 是 | SF，运单号所属的快递公司 | 电子面单号 |
| expressCompanyCode | String | 是 | SF2323242 | 物流公司编码 |
| userCode | String | 是 | M1111 | 代发商家编码 |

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
| 20000 | 数据未找到 |
| 51011 | 此邮件不能进行撤单操作 |
| 54038 | 查询电子面单不存在 |
| 54043 | 电子面单已使用，不能取消 |
| 70004 | 此订单已收件 |

---

## open.dropshipping.order.batch.allocate
**商家批量分配代发订单**

商家给已建立代发关系的厂家分配代发订单

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_dropshipping`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| dropshippingOrderCodeList | List<String> | 是 | ["111111", "222222"] | 代发订单编号列表，注意代发订单编号不是订单接口返回的oid，而是从代发订单列表/代发订单详情获取的，使用代发接口发货、取号、分配时需要使用dropshippingOrderCode（代发编号） |
| factoryCode | String | 是 | 88888888 | 厂家编码 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | DropshippingOrderResultDTO[] | 否 | [] | 响应列表 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1001 | 请求量太大 |
| 90106 | 代发厂家账户信息不存在 |
| 90137 | 厂家与商家不存在绑定关系 |
| 90219 | 代发订单编号列表为空 |

---

## open.dropshipping.order.batch.allocate.cancel
**商家批量取消分配代发订单**

商家取消已分配给厂家的代发订单

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_dropshipping`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| dropshippingOrderCodeList | List<String> | 是 | ["111111", "222222"] | 代发订单编号列表，注意代发订单编号不是订单接口返回的oid，而是从代发订单列表/代发订单详情获取的，使用代发接口发货、取号、分配时需要使用dropshippingOrderCode（代发编号） |
| cancelAllocateReason | String | 是 | "找到发货更快的厂家了" | 取消分配原因 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | DropshippingOrderResultDTO[] | 否 | [] | 响应列表 |

---

## open.dropshipping.order.batch.append
**商家批量追加代发订单**

商家基于交易主单追加代发订单，举例场景：赠品、补货、换货、其它等

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_dropshipping`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| appendRequestList | List<AppendDropshippingOrderRequest> | 是 | [] | 追加列表 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | DropshippingOrderAppendResultDTO[] | 否 | [] | 追加结果列表 |

---

## open.dropshipping.order.batch.delete
**商家批量删除代发订单**

【商家端】商家批量删除代发订单

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_dropshipping`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| dropshippingOrderCodeList | List<String> | 是 | ["111111", "222222"] | 代发订单编号列表（<=10个） |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | DropshippingOrderResultDTO[] | 否 | [] | 响应列表 |

---

## open.dropshipping.order.deliver
**代发订单发货**

代发订单发货

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_dropshipping`
- 授权角色: 厂家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| returnAddressId | Long | 否 | 22222 | 退货地址id |
| waybillCode | String | 是 | SF867889 | 电子面单号 |
| userCode | String | 是 | M1111 | 代发商家编码 |
| allocateOrderCode | String | 是 | F11111 | 代发订单编码 |
| expressCompanyCode | String | 是 | SF，运单号所属的快递公司 | 物流公司编码 |
| serialNumberList | List<String> | 否 | [] | SN码列表，30位以内字符，当代发订单详情和列表API出参serialNumberInfo.serialType（商品码类型）值包含[1]时，发货必传SN码 |
| imeiList | List<String> | 否 | [] | IMEI码列表，15-17位数字，当代发订单详情和列表API出参serialNumberInfo.serialType（商品码类型）值包含[2]时，发货必传IMEI码 |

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
| 1000 | expressCompanyCode非法 |
| 1001 | 请求量太大 |
| 10005 | 请求量太大 |
| 90124 | 当前订单不存在 |
| 90136 | 代发订单只能厂家查询 |
| 90140 | 运单号非法，不允许发货 |
| 90145 | 当前订单已被取消分配或已发货或已关闭 |

---

## open.dropshipping.order.detail.query
**获取代发订单详情**

获取代发订单详情

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_dropshipping`
- 授权角色: 厂家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| allocateOrderCode | String | 是 | D1111 | 代发订单编码 |
| userCode | String | 是 | M1111 | 代发商家编码 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | DsOrderDTO | 否 | {} | 代发订单 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1001 | 请求量太大 |
| 10005 | 请求量太大 |
| 90136 | 代发订单只能厂家查询 |
| 90144 | 代发订单不属于该厂家 |

---

## open.dropshipping.order.list
**获取代发订单列表**

获取代发订单列表

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_dropshipping`
- 授权角色: 厂家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| pageSize | Integer | 是 | 50 | 每页数据数（不超过50） |
| beginTime | Long | 是 | 1543817629000 | queryType的开始时间，单位毫秒，不能小于60天前，且需要小于结束时间，与结束时间间隔小于30分钟。 |
| endTime | Long | 是 | 1543817629000 | queryType的结束时间，单位毫秒，不能小于60天前。 |
| queryType | Integer | 是 | 1 | 查询类型[1:按分配时间查找][2:按更新时间查找] |
| sort | Integer | 否 | 1 | 排序类型[1:时间降序][2:时间升序]（默认降序） |
| allocateStatus | Integer | 否 | 2 | 订单分配状态[2:已取消][3:已分配未回传][4:已回传] （不传则代表查询所有状态订单） |
| cursor | String | 否 | 157356441188_2021345676543 | 游标内容，第一次传空串，之后传上一次的cursor返回值，若返回“nomore”则标识到底 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | QueryOrderListDTO | 否 | {} | 代发订单列表 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1000 | 结束时间与开始时间差需要在30分钟以内 |
| 1001 | 请求量太大 |
| 10005 | 请求量太大 |
| 90136 | 代发订单只能厂家查询 |

---

## open.dropshipping.order.logistics.update
**代发订单更新运单号**

代发订单更新运单号

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_dropshipping`
- 授权角色: 厂家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| waybillCode | String | 是 | 代发订单更新运单号 | 电子面单号 |
| expressCompanyCode | String | 是 | SF | 物流公司编码 |
| userCode | String | 是 | M1111 | 代发商家编码 |
| allocateOrderCode | String | 是 | F1111 | 代发订单编码 |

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
| 90141 | 运单号非法，不允许更新物流信息 |

---

## open.dropshipping.order.merchant.detail
**商家获取代发订单详情**

【商家端】商家主动查询自己的代发订单详情

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_dropshipping`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| dropshippingOrderCode | String | 是 | 1234567890 | 代发订单编码 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | DropshippingOrderDetailDTO | 否 | {} | 代发订单详情 |

---

## open.dropshipping.order.merchant.list
**商家获取代发订单列表**

【商家端】商家主动拉取需要代发的订单列表信息

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_dropshipping`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| cursor | String | 否 | 157356441188_2021345676543 | 游标内容（第一次传空串，之后传上一次的cursor返回值） |
| pageSize | Integer | 是 | 50 | 每页最大条数 |
| factoryCode | String | 否 | 厂家编码 | 厂家编码 |
| dropshippingStatus | Integer | 是 | 0 | 代发状态：（0-全部状态）、（1-待分配）、 （2-已取消分配）、（3-已分配未回传）、（4-已分配已回传） |
| orderStatus | Integer | 是 | 0 | 订单状态：（0-全部状态）、（100-待发货）、（200-已发货）、（500-已关闭） |
| refundStatus | Integer | 是 | 0 | 售后状态：（0-全部状态）、（100-无售后）、（200-售后中）、（500-售后完成） |
| orderType | Integer | 是 | 200 | 订单类型：（100- 交易主单、200-赠品、300-补货、400-换货、1000-其它） |
| queryType | String | 是 | PAT_TIME | 查询类型：PAT_TIME-按支付时间  CREATE_TIME-按创建时间 备注：需与beginTime与endTime配合使用 |
| beginTime | Long | 是 | 1662013200000 | 查询起始时间，单位毫秒（查询起始时间大于0） |
| endTime | Long | 是 | 1662013200001 | 查询结束时间，单位毫秒（查询结束时间不小于查询起始时间且查询结束时间与查询起始时间间隔小于30天） |
| sort | Integer | 否 | 0 | 排序方式 （0 时间降序 1 时间升序，默认0降序） |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | QueryDropshippingOrderCursorListDTO | 否 | {} | 代发订单列表 |

---

## open.dropshipping.relation.list
**商家获取商家与厂家代发关系列表**

【商家端】商家主动拉取其与厂家的所有绑定关系数据（包括申请中、已解绑等）

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_dropshipping`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| factoryCode | String | 否 | 88888888 | 厂家编码 |
| beginApplyTime | Long | 否 | 1662013200000 | 申请绑定起始时间 |
| endApplyTime | Long | 否 | 1662015000001 | 申请绑定结束时间 |
| pageIndex | Integer | 是 | 1 | 第几页 |
| pageSize | Integer | 是 | 50 | 每页大小 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | QueryDropshippingRelationPagingDTO | 否 | {} | 结果数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 90107 | 代发商家账号信息不存在 |

---

## open.dropshipping.relation.merchant.batch.apply
**商家批量申请绑定厂家**

【商家端】商家线上申请与厂家建立代发绑定关系

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_dropshipping`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| applyRequestList | List<ApplyBindFactoryRequest> | 是 | [{}] | 绑定申请列表 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | List<DropshippingResultDTO> | 否 | [{}] | 响应列表 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1001 | 请求量太大 |

---

## open.dropshipping.relation.merchant.batch.unbind
**商家批量解绑厂家**

商家线上解除与厂家建立的代发绑定关系（

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_dropshipping`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| unbindRequestList | List<UnbindFactoryRequest> | 否 | [] | 解除绑定列表 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | DropshippingResultDTO[] | 否 | [] | 响应列表 |

---

## open.dropshipping.role.query
**代发用户查询身份类型**

代发用户查询身份类型，身份类型包括：
0.未知身份；
1.商家；
2.厂家

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_dropshipping`
- 授权角色: 厂家

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| data | DsIdentityDTO | 否 | {} | 身份类型 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |

---
