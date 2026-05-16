# 售后退款API

模块: `open.refund.*`
接口数量: 11

---

## open.refund.comment.basic.list
**获取售后协商历史**

获取售后协商历史信息，包含节点、角色和时间

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_refund`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| refundId | Long | 是 | 1234567 | 退款id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | List<RefundBasicCommentDTO> | 否 | [] | 结果数据 |

---

## open.refund.confirm.and.send
**商家确认收货并发货**

换货场景下，商家确认收到了买家寄回的旧商品，并给买家寄送了换货的新商品，商家确认收货并发换货

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_refund`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| refundId | Long | 是 | 2016300011212478 | 退款单id |
| expressNo | String | 是 | SF1232345 | 快递单号 |
| expressCode | Integer | 是 | 1 | 快递公司code，详情查看[快递公司编码@https://open.kwaixiaodian.com/docs/dev?pageSign=3d4aa40abaab83c4a5f5839f6848dcb71614264033704] |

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

## open.refund.direct.refund
**商家直接退款给买家**

适用于退货退款和换货场景，商家操作直接退款给消费者，无需寄回商品，因此请谨慎操作：
1.退货退款场景，待商家处理买家退货退款诉求时，可以直接退款给买家。
2.换货场景，换货单在待处理状态、商家同意换货后、商家拒绝换货后、买家申请平台介入后，都可以直接退款给买家；换货单在商家确认收货并发货后、完整的换货流程结束后，不可以直接退款给买家

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_refund`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| refundId | Long | 是 | 23193001789163626 | 售后单id |
| refundVersion | Long | 是 | 1689315288179 | 售后单版本信息，值为为售后单的最近更新时间updateTime时间戳值 |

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

## open.refund.reject
**商家拒绝收货退款**

1.商家拒绝仅退款申请、拒绝退货退款申请、拒绝换货申请
2.商家拒绝收货
3.商家修改售后单类型（退货退款——>仅退款，仅退款——>退货退款，换货——>退货退款）

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_refund`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| refundId | Long | 是 | 129230087 | 退款单id |
| reasonCode | Integer | 是 | 11 | 拒绝原因code，详情查看获取售后拒绝原因列表API open.refund.reject.reason |
| rejectDesc | String | 否 | 已协商完毕 不需要退款 | 拒绝相关描述，该字段是否必填由获取售后拒绝原因列表中返回的requiredRejectDesc字段决定 |
| rejectImages | List<String> | 否 | [] | 拒绝相关图片，最多支持6张图片，该字段是否必填由获取售后拒绝原因列表中返回的requiredRejectImage字段决定 |
| refundVersion | Long | 是 | 1617096402066 | 退款单版本，退款详情或退款列表中返回的更新时间(updateTime)字段 |
| editHandlingWay | Integer | 否 | 1 | 修改的退款方式 |
| editReturnAddressId | Long | 否 | 12345 | 修改的退货地址 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1正确，其他返回码表示接口未执行成功 |
| error_msg | String | 否 | SUCCESS | 返回码描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 当前退款状态不可操作 |
| 300006 | 退款单id为空 |
| 300011 | 退款单不存在 |
| 300101 | 拒绝原因无效 |
| 300102 | 当前拒绝原因，描述为必填 |
| 300103 | 当前拒绝原因，图片为必填 |
| 300105 | 拒绝退款时接口返回“业务处理失败”，“数据已经发生变更”。原因是退款单有版本概念，退款单数据有变更时，版本也会变更，版本为最近变更的时间戳，如果更改老版本的退款单会报错 |
| 300106 | 图片转存失败 |
| 300110 | 当前拒绝原因，描述过长 |
| 3616 | 当前退款单状态已更新 |
| 3636 | 当前退款单协商状态已更新 |

---

## open.refund.reject.reason
**获取售后拒绝原因列表**

根据售后单ID获取仅退款和退货退款拒绝原因列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_refund`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| refundId | Long | 是 | 129230087 | 退款单id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1正确，其他返回码表示接口未执行成功 |
| error_msg | String | 否 | SUCCESS | 返回码描述 |
| data | List<MerchantRefundRejectReasonView> | 否 | [] | 原因列表 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 300011 | 退款单不存在 |

---

## open.refund.submit.returnInfo
**商家代客填写退货单号**

商家代客填写退货单号

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_refund`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| refundId | Long | 是 | 12412413 | 退款单号 |
| expressNo | String | 是 | 1241241 | 快递单号 |
| expressCode | Integer | 是 | 10 | 快递公司编号，详情查看[快递公司编码@https://open.kwaixiaodian.com/docs/dev?pageSign=3d4aa40abaab83c4a5f5839f6848dcb71614264033704] |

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
| 1000 | 售后状态已更新 |

---

## open.seller.order.refund.approve
**商家同意退款**

1.售后单类型为仅退款时,调用该API完成退款操作
2.售后单类型为退货退款时,使用[open.seller.order.refund.returngoods.approve(商家同意退货API)@https://open.kwaixiaodian.com/zone/docs/api?name=open.seller.order.refund.returngoods.approve&version=1]完成同意退货操作

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_refund`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| refundId | Long | 是 | 129230087 | 退款单编号 |
| desc | String | 否 | 说明 | 退款说明（预计4月中旬下线） |
| refundAmount | Long | 是 | 1000 | 退款金额 单位：分 |
| status | Integer | 否 | 1 | 退款单当前状态 |
| negotiateStatus | Integer | 否 | 1 | 协商状态，枚举： [1, "待商家处理"] [2, "商家同意"] [3, "商家驳回，等待买家修改"] |
| refundHandingWay | Integer | 否 | 1 | 退款方式，枚举：[0, "未知"] [1, "退货退款"] [10,"仅退款"] |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1正确，其他返回码表示接口未执行成功 |
| error_msg | String | 否 | SUCCESS | 返回码描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 16 | 请求过于频繁 |
| 21 | 当前退款单状态已更新 |
| 1004 | 服务繁忙 |
| 3616 | 当前退款单状态已更新 |
| 6002 | 保证金余额不足 |
| 300009 | 退款金额为0 |
| 300011 | 退款单不存在 |
| 300013 | 买家取消退款 |
| 300014 | 退款单状态已更新 |
| 300108 | 输入的退款金额与退款单实际金额不匹配 |

---

## open.seller.order.refund.confirm.receipt
**商家确认收货**

仅适用于[退货退款@red]售后单
1.仅支持售后单类型为退货退款调用，此API会确认收货并直接给买家退款
2.仅支持在退款单状态为“22平台介入-已确认退货退款”“30商品回寄信息待买家更新”“40商品回寄信息待卖家确认”时调用此API
3.当售后单详情的returnFreightInfo没有值时，此API只需传refundId，returnFreight退货运费相关字段都不要传，否则会报错
4.当售后单详情的returnFreightInfo有值时，且需要同意退货运费时，此API需传refundId、returnFreightHandlingAdvice、returnFreightAmount，若退货运费金额未传或值不一致会报错
5.当售后单详情的returnFreightInfo有值时，且需要拒绝退货运费时，此API需传refundId、returnFreightHandlingAdvice、returnFreightRejectDesc、returnFreightRejectImages

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_refund`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| refundId | Long | 是 | 2016300011212478 | 退款单id |
| status | Integer | 否 | 10 | 当前退款单状态，枚举：仅支持退款单状态为 [22, "平台介入-已确认退货退款"]  [30, "商品回寄信息待买家更新"]  [40, "商品回寄信息待卖家确认"]  时，可调用确认收货接口 |
| returnFreightHandlingAdvice | Integer | 否 | 1 | 售后单详情的returnFreightInfo有值时填写，无值时不要填写。退货运费处理意见：1 同意，当选择[同意时运费金额必填@red]；2 拒绝，当选择[拒绝时拒绝原因和图片必填@red] |
| returnFreightAmount | Long | 否 | 10 | 当returnFreightHandlingAdvice(运费处理意见)为1(同意)时，运费金额[必传@red]且值为售后单详情出参returnFreightInfo. returnFreightAmount（商责退货运费金额） |
| returnFreightRejectDesc | String | 否 | 拒绝原因 | 当returnFreightHandlingAdvice(运费处理意见)为2(拒绝)时，拒绝原因描述[必传@red]，长度少于300 |
| returnFreightRejectImages | List<String> | 否 | ["图片链接"] | 当returnFreightHandlingAdvice(运费处理意见)为2(拒绝)时，拒绝原因图片列表[必传@red]，最多6张 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1正确，其他返回码表示接口未执行成功 |
| error_msg | String | 否 | SUCCESS | 返回码描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 退货运费缺少必填项内容 |
| 300006 | 退款单id为空 |
| 300008 | 退费方式错误 |
| 300011 | 退款单不存在 |
| 300106 | 图片转存失败 |
| 300114 | 运费处理金额错误 |

---

## open.seller.order.refund.detail
**获取售后单详情**

根据售后单id查询售后单详情，handlingway为售后方式，status为售后状态

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_refund`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| refundId | Long | 是 | 129230087 | 售后单id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1正确，其他返回码表示接口未执行成功 |
| data | MerchantRefundDetailDataView | 否 | {} | 售后单信息 |
| error_msg | String | 否 | SUCCESS | 返回码说明 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 16 | 请求过于频繁 |
| 300006 | 退款单id为空 |
| 300011 | 退款单不存在 |
| 300012 | 不能操作他人退款单 |
| 300027 | 该操作不支持JD退款单 |

---

## open.seller.order.refund.pcursor.list
**获取售后单列表**

查询商家售后单列表(游标方式)，可根据订单id查询关联的全量售后单列表，handlingway为售后方式，status为售后状态

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_refund`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| beginTime | Long | 是 | 1543817629000 | 订单生成的开始时间（单位毫秒），在当前时间的近90天内，不能大于90天，且小于截止时间 |
| endTime | Long | 是 | 1543817629000 | 订单生成的截止时间（单位毫秒）在当前时间的近90天内，不能大于90天，且大于开始时间，且与开始时间的时间范围不大于1天  (与开始时间的时间范围建议做成随时可配置，该范围可能在活动期间随时变化，比如变成小时级或者分钟级)。 |
| type | Integer | 是 | 8 | 退款单请求类型，8 等待退款 9 全部退款订单 |
| pageSize | Integer | 是 | 50 | 每次请求数量，最多一页100条 |
| currentPage | Long | 是 | 1 | 当前页码 |
| sort | Integer | 否 | 1 | 排序方式，1时间降序 2时间升序 ，默认降序 |
| queryType | Integer | 否 | 1 | 查找方式，1按创建时间查找  2按更新时间查找 ，默认创建时间 |
| negotiateStatus | Integer | 否 | 1 | 协商状态，1待商家处理 2 商家同意 3商家驳回，等待买家修改 默认返回所有数据 |
| pcursor | String | 是 | 1543843735000_1 | 游标内容，第一次传空串，之后传上一次的pcursor返回值，若返回“nomore”则标识到底 |
| status | Integer | 否 | 10 | 退款状态，枚举：[10, "买家已经申请退款，等待卖家同意"] [12, "卖家已拒绝，等待买家处理"] [20, "协商纠纷，等待平台处理"] [30, "卖家已经同意退款，等待买家退货"] [40, "买家已经退货，等待卖家确认收货"] [45, "卖家已经发货，等待买家确认收货"] [50, "卖家已经同意退款，等待系统执行退款"] [60, "退款成功"] [70, "退款关闭"] |
| option | RefundPageOption | 否 | {} | 选项 |
| orderId | Long | 否 | 2412314120000 | 订单id，可根据订单id查询关联的所有售后单列表 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1正确，其他返回码表示接口未执行成功 |
| data | MerchantRefundListDataView | 否 | {} | 售后单列表信息 |
| error_msg | String | 否 | SUCCESS | 返回码描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 13 | 参数不合法 |
| 16 | 请求过于频繁 |
| 51 | pageSize 应为20 |
| 53 | page number 过大 |
| 300002 | 退款单类型错误 |
| 300003 | 结束时间必须大于开始时间 |
| 300005 | 开始时间不能大于90天前 |
| 300019 | 时间范围超限 |
| 300107 | 状态无效 |
| 300109 | 退款单请求类型为等待退款时，退款单状态列表中不能包含非等待退款的状态 |

---

## open.seller.order.refund.returngoods.approve
**商家同意退货**

1.商家同意退货
2.商家同意换货

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_refund`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| refundId | Long | 是 | 123455 | 退款单id |
| refundAmount | Long | 是 | 1000 | 退款金额 单位：分，仅用于校验和当前退款单的退款金额是否一致；当用于"商家同意换货"场景时，金额传入0 |
| addressId | Long | 否 | 123456 | 退货地址id，不传使用默认退货地址，可以通过获取商家地址列表API（open.address.seller.list）获取商家的退货地址 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1正确，其他返回码表示接口未执行成功 |
| error_msg | String | 否 | SUCCESS | 返回码描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 16 | 请求过于频繁 |
| 21 | 当前退款单状态已更新 |
| 3616 | 当前退款单状态已更新 |
| 300006 | 退款单id为空 |
| 300008 | 退费方式错误 |
| 300009 | 退款金额为0 |
| 300107 | 地址ID无效 |

---
