# 快分销API

模块: `open.distribution.*`
接口数量: 91

---

## open.distribution.activity.item.share.create
**团长招商活动商品分享链接生成**

团长普通/专属招商活动一级团商品选品中心分享链接

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| leaderExtParams | String | 是 | ewqda2132 | 外部自定义扩展参数，不可包括"_","&"等特殊符号，满足正则表达式"^[a-zA-Z0-9.~-]{1,99}$" |
| itemId | Long | 是 | 312412312312 | 商品id |
| activityId | Long | 是 | 323123 | 活动id |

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
| shareLink | String | 否 | 〓XRo7DP9wKsb262〓复淛整段，咑ベ 開【快sんǒuAPP】退分账卡单fix1  | 分享口令 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 25000 | 生成活动商品分享链接扩展参数不合法 |

---

## open.distribution.cps.clipmcn.order.detail
**getMcnOrderDetail**

获取二创机构订单详情

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| distributorId | Long | 否 | 1 | 1 |
| clipUserId | Long | 否 | 1 | 1 |
| oid | Long | 否 | 1 | 1 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| orderView | CpsMcnOrderView | 否 | {} | 1 |
| baseRespInfo | KwaishopDistributeBaseRespInfo | 否 | {} | 1 |
| result | Integer | 否 | 1 | 返回码，1成功 |

---

## open.distribution.cps.clipmcn.order.list
**listMcnOrder**

二创订单列表查询

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| sortType | Integer | 否 | 1 | 排序类型 [1:按指定查询类型降序] [2:按指定查询类型升序] |
| cpsOrderStatus | Integer | 否 | 1 | 分销订单状态 [0:全部订单] [30:已付款] [50:已收货] [60:已结算] [80:已失效] |
| distributorId | Long | 否 | 60 | 达人ID [0:全部达人] |
| clipUserId | Long | 否 | 1 | 剪手ID |
| endTime | Long | 否 | 1221312321 | 结束时间 |
| beginTime | Long | 否 | 1232132 | 起始时间(单位: 毫秒， 起始时间为90天内，且订单时间跨度不超过7天) |
| pcursor | String | 否 | 123_1 | 起始时间(单位: 毫秒， 起始时间为90天内，且订单时间跨度不超过7天) |
| queryType | Integer | 否 | 1 | 查询类型 [1:按分销订单创建时间查询] [2:按分销订单更新时间查询][4:按订单实际创建时间查询] |
| pageSize | Integer | 否 | 10 | 分页大小不超过100 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| orderView | List<CpsMcnOrderView> | 否 | [] | 订单信息列表 |
| baseRespInfo | KwaishopDistributeBaseRespInfo | 否 | {} | 基础返回 |
| pcursor | String | 否 | 123_1 | 分销订单位点游标(下一次请求透传，返回"nomore"标识为结束) |
| result | Integer | 否 | 1 | 返回码，1成功 |

---

## open.distribution.cps.distributor.order.comment.list
**分销达人推广订单评论（批量）**

分销达人推广订单评论（批量）

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 达人

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| oid | List<Long> | 否 | [] | 分销订单Id列表 |
| sellerId | Long | 否 | 1151494478 | 分销订单商家Id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 返回错误信息 |
| data | CpsDistributorOrderCommentListView | 否 | {} | 返回数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1802007 | 订单评论查询参数不合法 |
| 1802008 | 订单达人与订单号不匹配 |
| 1802009 | 订单评论查询结果异常 |
| 1802006 | 订单评论查询结果为空 |
| 1802010 | 订单长度超过限制 |
| 1802011 | 订单商家与订单号不匹配 |

---

## open.distribution.cps.distributor.order.cursor.list
**分销达人推广订单列表(游标方式)**

分销达人推广订单列表(游标方式)
24.10.15 新增上线 出参cpsOrderStatus分销订单状态＝40为已发货。若之前使用其他方案判断已发货，请尽快更新逻辑进行兼容，并更新数据，以防使用有误。

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 达人

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| cpsOrderStatus | Integer | 否 | 30 | 分销订单状态 [0:全部订单] [30:已付款] [50:已收货] [60:已结算] [80:已失效] |
| pageSize | Integer | 否 | 100 | 页大小(最大限制为100) |
| sortType | Integer | 是 | 1 | 排序类型 [1:按指定查询类型降序] [2:按指定查询类型升序]，必传 |
| queryType | Integer | 是 | 1 | 查询类型 [1:按订单下单时间查询] [2:按分销订单更新时间查询][3:按订单支付时间查询]，必传 （PS：订单需支付后才能从接口查到） |
| beginTime | Long | 否 | 123456 | 起始时间(毫秒)，不能小于90天前，且需要小于结束时间 |
| endTime | Long | 否 | 123456 | 结束时间(毫秒)，且与开始时间的时间范围不大于7天 (与开始时间的时间范围建议做成随时可配置，该范围可能在活动期间随时变化，比如变成小时级或者分钟级) |
| pcursor | String | 否 | 123456_1 | 分销订单位点游标 (请求透传，"nomore"标识后续无数据) |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 返回错误信息 |
| data | CpsDistributorOrderCursorListView | 否 | {} | 返回数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1802000 | 订单参数不合法 |
| 1802001 | 订单查询结果为空 |
| 1802002 | 订单拉取页大小超出限制 |
| 1802003 | 开始时间大于结束时间 |
| 1802004 | 时间范围超限 |
| 1802005 | 开始时间超限 |

---

## open.distribution.cps.kwaimoney.link.create
**创建快赚客推广链接**

创建快赚客推广链接

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 快赚客

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| linkType | Integer | 是 | 100 | 链接类型，100-直播间链接，101-商品链接 |
| linkCarrierId | String | 是 | 2153705985 | 携带id（达人快手id或商品id） |
| comments | String | 是 | 备注 | 备注（透传字段，拉取订单接口返回） |
| cpsPid | String | 是 | ks_2153646980_102_UsPG8hEvtaE | 快赚客推广位 cps pid |
| genPoster | Boolean | 否 | false | 是否返回海报信息（默认值false，不返回海报信息） |
| customContent | String | 否 | "" | 自定义文案 |
| activityId | Long | 否 | 123456789 | 一级活动id |
| secondActivityId | Long | 否 | 234567891 | 二级活动id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| data | DistributeCpsPidLinkDto | 否 | {} | 推广链接信息 |
| result | Integer | 否 | 1 | 结果状态 |
| error_msg | String | 否 | SUCCESS | 错误描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1800606 | 创建站外推广链接失败 |
| 1800608 | 暂无站外分销推广权限 |
| 1800601 | 请求参数不能为空 |
| 1800607 | 站外推广链接类型不匹配 |

---

## open.distribution.cps.kwaimoney.link.parse
**解析快赚客分享口令**

解析快赚客分享口令

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 快赚客

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| cpsLink | String | 是 | ##X-gtorKCh2GS3BG## 复制此消息 ，打开【快手】直接购买！\n----------------\n测试商品勿拍不发货试-flower1664248118072\n【在售价】1.00 元 | 口令 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | ParseInfo | 否 | {} | 解析后信息 |

---

## open.distribution.cps.kwaimoney.link.transfer
**快赚客转链转化接口**

快赚客转链转化接口

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 快赚客

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| cpsLink | String | 是 | ##X3A46KdxTut81eV## 复制此消息 ，打开【快手】直接购买！ ---------------- 测试商品勿拍不发货试-flower1662088832439 【在售价】2.00 元 | 转链文案 |
| kwaimoneyId | List<Long> | 是 | [123221,223232,32454] | 快赚客ID集合  数量不超过20 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 状态码 |
| error_msg | String | 否 | SUCCESS | 错误信息 |
| data | TransKwaiMoneyCpsLinkDataVO | 否 | {} | 响应数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 100002 | 推广位转链失败，推广位cps_id与用户不匹配 |
| 100003 | 推广位转链无权限 |
| 100001 | 推广位转链失败 |

---

## open.distribution.cps.kwaimoney.new.promotion.effect.detail
**查询快赚客拉新推广效果数据明细**

查询快赚客拉新推广效果数据明细

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 快赚客

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| startTime | String | 是 | 20210101 | 开始时间，格式yyyyMMdd，左闭右闭 |
| endTime | String | 是 | 20210201 | 结束时间，格式yyyyMMdd，左闭右闭 |
| offset | Integer | 是 | 0 | 分页偏移量 |
| limit | Integer | 是 | 10 | 分页每页数量，阈值1000 |
| orderField | Integer | 否 | 1 | 排序字段：1-拉新量 |
| orderType | Integer | 否 | 1 | 排序规则：1-降序， 2-升序 |
| cpsPid | String | 否 | ks_2337072173_102_h8m7mnbcx7s | 推广位 |
| linkType | String | 否 | 100 | 物料类型：100-直播间，101-商品 |
| carrierId | Long | 否 | 12467567456 | 主播id或商品id |
| buyerType | Integer | 否 | 0 | 买家类型：0-平台新，1-电商新，2-平台回 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | KwaimoneyNewPromotionEffectDetailDataPageResult | 否 | {} | 结果 |

---

## open.distribution.cps.kwaimoney.new.promotion.effect.trend
**查询快赚客拉新推广效果趋势数据**

查询快赚客拉新推广效果趋势数据

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 快赚客

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| startTime | String | 是 | 20210101 | 开始日期，格式yyyyMMdd，左闭右闭 |
| endTime | String | 是 | 20210201 | 结束日期，格式yyyyMMdd，左闭右闭 |
| cpsPid | String | 否 | ks_2337072173_102_h8m7mnbcx7s | 推广位 |
| linkType | String | 否 | 100 | 物料类型：100-直播间，101-商品 |
| carrierId | Long | 否 | 3746417700087 | 主播id或商品id |
| buyerType | Integer | 否 | 1 | 买家类型：0-平台新，1-电商新，2-平台回 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | List<KwaimoneyNewPromotionTrendData> | 否 | [] | 数据列表 |

---

## open.distribution.cps.kwaimoney.order.detail
**站外分销快赚客订单详情查询**

站外分销快赚客订单详情查询

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 快赚客

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| oid | Long[] | 是 | [1001] | 订单号列表，最多支持10个订单 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | CpsKwaimoneyOrdersView[] | 否 | [] | 订单数据 |

---

## open.distribution.cps.kwaimoney.order.list
**查询快赚客分销订单**

快赚客获取分销推广订单

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 快赚客

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| cpsOrderStatus | Integer | 是 | 0 | 分销订单状态 [0:全部订单] [30:已付款] [50:已收货] [60:已结算] [80:已失效] |
| pageSize | Integer | 是 | 20 | 页大小(最大限制为100) |
| sortType | Integer | 是 | 1 | 排序类型 [1:按指定查询类型降序] [2:按指定查询类型升序] |
| queryType | Integer | 是 | 1 | 查询类型 [1:按分销订单创建时间查询] [2:按分销订单更新时间查询] |
| beginTime | Long | 是 | 1614855875000 | 起始时间(毫秒)，不能小于90天前，且需要小于结束时间 |
| endTime | Long | 是 | 1614855875000 | 结束时间(毫秒)，且与开始时间的时间范围不大于7天 (与开始时间的时间范围建议做成随时可配置，该范围可能在活动期间随时变化，比如变成小时级或者分钟级) |
| pcursor | String | 是 | 1614855875000_1 | 分销订单位点游标 (请求透传，"nomore"标识后续无数据) |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 返回信息 |
| data | CpsKwaimoneyOrderPcusorView | 否 | {} | 订单数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1802000 | 参数异常 |
| 1802001 | 订单查询结果为空 |
| 1802002 | 订单拉取超过最大记录数 |
| 1802003 | 开始时间大于结束时间 |
| 1802004 | 时间跨度大于7天 |
| 1802005 | 开始时间超限 |

---

## open.distribution.cps.kwaimoney.pid.create
**创建快赚客推广位**

创建快赚客推广位

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 快赚客

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| promotionBitName | String | 是 | 推广位名称 | 推广位名称 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| data | DistributeCpsPidDto | 否 | {} | 推广位信息 |
| result | Integer | 否 | 1 | 结果状态，1-成功 |
| error_msg | String | 否 | SUCCESS | 错误描述 |

---

## open.distribution.cps.kwaimoney.pid.list
**查询快赚客推广位**

查询快赚客推广位

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 快赚客

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| page | Integer | 是 | 1 | 页码 |
| pageSize | Integer | 是 | 10 | 分页大小 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 结果状态，1-成功 |
| error_msg | String | 否 | SUCCESS | 错误描述 |
| data | ListCpsKwaiMoneyPidData | 否 | {} | 响应数据 |

---

## open.distribution.cps.kwaimoney.pid.update
**更新快赚客推广位**

更新快赚客推广位

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 快赚客

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| promotionBitName | String | 是 | 推广位名称 | 推广位名称 |
| cpsPid | String | 是 | ks_1850353948_102_pJc0kzK5d2M | cps pid |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 结果状态，1-成功 |
| error_msg | String | 否 | SUCCESS | 错误描述 |

---

## open.distribution.cps.kwaimoney.selection.channel.list
**获取站外分销选品频道列表**

获取站外分销选品频道列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 快赚客

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 响应码 |
| error_msg | String | 否 | SUCCESS | 响应信息 |
| data | DistributeKwaimoneyChannelInfo[] | 否 | [] | 响应数据 |

---

## open.distribution.cps.kwaimoney.selection.item.detail
**获取站外分销商品详情**

获取站外分销商品详情

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 快赚客

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | List<Long> | 是 | [1001] | 查询的商品ID，上限10个 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 响应码 |
| error_msg | String | 否 | SUCCESS | 响应信息 |
| data | List<DistributeKwaimoneyItemInfoTOForDetail> | 否 | [] | 响应数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 24102 | 分销计划不存在或已关闭 |

---

## open.distribution.cps.kwaimoney.selection.item.list
**获取站外分销商品列表**

获取站外分销商品列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 快赚客

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| rangeList | List<RangeList> | 否 | [] | 范围筛选列表 |
| sortType | String | 否 | DEFAULT_SORT | 排序规则：DEFAULT_SORT-默认，RATE_ASC-佣金比率升序，RATE_DESC-佣金比率降序，PRICE_ASC-价格升序，PRICE_DESC-价格降序，VOLUME_ASC-30天销量升序，VOLUME_DESC-30天销量降序 |
| pageIndex | String | 是 | string | 分页游标，第一次请求不需传参，后续请求使用上次请求返回的值 |
| channelId | List<Long> | 否 | [123,456] | 频道id列表 |
| pageSize | Integer | 是 | 20 | 分页大小，最大不超过200 |
| expressType | Integer | 否 | 1 | 0或者不传：无筛选，1：不包邮，2:包邮 |
| planType | Integer | 是 | 1 | 分销计划类型。1-普通计划，2-商品定向4-店铺定向，5-专属计划，6-普通招商，7-专属招商 |
| keyword | String | 否 | 关键词 | 搜索关键词 |
| itemLevel | String | 否 | L1 | 商品分层等级。L1-新品上线,L2-达标分销商品,L3-优质好物,L4-行业爆款,L5-行业尖货 |
| sellerId | Long | 否 | 123456 | 卖家ID |
| itemTag | List<String> | 否 | [     "distribute_brand_item",     "kfx_activity_tag_kfxksyx"   ] | 商品标签 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 错误信息 |
| data | DistributeKwaimoneySelectionItemData | 否 | {} | 返回数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1803000 | 每次获取记录最大条数为200 |

---

## open.distribution.cps.leader.order.cursor.list
**分销团长订单列表(游标方式)**

分销团长订单列表(游标方式)
24.10.15 新增上线 出参cpsOrderStatus分销订单状态＝40为已发货。若之前使用其他方案判断已发货，请尽快更新逻辑进行兼容，并更新数据，以防使用有误。

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| sortType | Integer | 是 | 1 | 排序类型 [1:按指定查询类型降序] [2:按指定查询类型升序] |
| queryType | Integer | 是 | 1 | 查询类型 [1:按分销订单创建时间查询] [2:按分销订单更新时间查询][4:按订单实际创建时间查询] [6:按订单结算时间查询] |
| cpsOrderStatus | Integer | 是 | 60 | 分销订单状态 [0:全部订单] [30:已付款] [50:已收货] [60:已结算] [80:已失效] |
| distributorId | Long | 是 | 1234532143543 | 达人ID [0:全部达人] |
| beginTime | Long | 是 | 1234532143543 | 起始时间(单位: 毫秒， 起始时间为90天内，且订单时间跨度不超过7天) |
| endTime | Long | 是 | 1619616185978 | 结束时间(单位: 毫秒) |
| pcursor | String | 否 | 123_1 | 分销订单位点游标(下一次请求透传，返回"nomore"标识为结束) |
| pageize | Integer | 是 | 20 | 页面大小[最大不超过100] |
| fundType | Integer | 否 | 1 | 资金流转类型 [1:服务费收入订单] [2:服务费支出订单] |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 返回错误信息 |
| data | CpsLeaderOrderDataView | 否 | {} | 团长订单数据 |

---

## open.distribution.cps.leader.order.detail
**分销团长订单详情**

分销团长订单详情
24.10.15 新增上线 出参cpsOrderStatus分销订单状态＝40为已发货。若之前使用其他方案判断已发货，请尽快更新逻辑进行兼容，并更新数据，以防使用有误。

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| oid | Long | 是 | 123 | 订单ID |
| sellerId | Long | 否 | 123 | 卖家ID |
| fundType | Integer | 否 | 1 | 资金流转类型 [1:服务费收入订单] [2:服务费支出订单] |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | CpsLeaderOrderView[] | 否 | [] | 订单信息 |

---

## open.distribution.cps.link.create
**推广链接创建接口**

推广链接创建接口

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| cpsPid | String | 是 | ks_1_2 | 推广位pid |
| linkType | Integer | 是 | 100 | 推广链接类型 100-直播间 |
| linkCarrierId | String | 是 | 123456 | 推广链接载体ID 直播间则为推广主播用户快手ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 返回码描述 |
| data | DistributeCpsPidLinkView | 否 | {     "linkType": 100,     "linkCarrierId": "123456",     "linkUrl": "https://kuaishou.com/v",     "linkCode": "打开【快手】直接观看！",     "cpsPid": "ks_1_2",     "createTime": "1605502713341" } | 推广链接信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1800600 | 系统错误 |
| 1800601 | 请求参数不能为空 |
| 1800606 | 创建站外推广链接失败 |
| 1800607 | 站外推广链接类型不匹配 |
| 1800608 | 暂无站外分销推广权限 |

---

## open.distribution.cps.pid.create
**推广位创建接口**

推广位创建接口

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| promotionBitName | String | 是 | 推广位名称 | 推广位名称 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 返回码描述 |
| data | DistributeCpsPidView | 否 | {     "cpsPid": "ks_1_2",     "createTime": "1605498761523",     "promotionBitName": "推广位名称测试",     "status": 1 } | 推广位数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1800600 | 系统错误 |
| 1800601 | 请求参数不能为空 |
| 1800602 | 创建站外推广位失败 |
| 1800603 | 已创建站外推广位，请稍后尝试查询 |
| 1800608 | 暂无站外分销推广权限 |

---

## open.distribution.cps.pid.query
**推广位查询接口**

推广位查询接口

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| page | Integer | 是 | 1 | 页码 |
| pageSize | Integer | 是 | 10 | 页大小，最大50 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 返回码描述 |
| data | DistributeCpsPidListView | 否 | {     "total": "2",     "cpsPidList": [         {             "cpsPid": "ks_1_2",             "createTime": "1605498761523",             "promotionBitName": "推广位测试1",             "status": 1         },         {             "cpsPid": "ks_1_3",             "createTime": "1605334096195",             "promotionBitName": "推广位测试2",             "status": 1         }     ] } | 推广位列表信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1800600 | 系统错误 |
| 1800601 | 请求参数不能为空 |
| 1800604 | 页大小超出限制 |
| 1800605 | 查询站外推广位列表失败 |
| 1800608 | 暂无站外分销推广权限 |

---

## open.distribution.cps.promoter.order.detail
**分销达人订单详情**

分销达人订单详情
24.10.15 新增上线 出参cpsOrderStatus分销订单状态＝40为已发货。若之前使用其他方案判断已发货，请尽快更新逻辑进行兼容，并更新数据，以防使用有误。

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 达人

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| oid | Long | 是 | 3243242 | 订单ID |
| sellerId | Long | 是 | 43434343 | 卖家ID （请不要传主播的id，不知道情况下传 0 即可） |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | CpsDistributorOrderView | 否 | {} | 订单信息 |

---

## open.distribution.cps.promotion.brand.theme.brand.list
**获取品牌好货品牌列表**

平台运营人员根据专题模块属性不同，人工招商后，配置的商品

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| themeId | Long | 否 | 3563 | 专题ID |
| pcursor | String | 否 | 6 | 游标 |
| subThemeId | Long | 否 | 546354 | 子主题ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | BrandThemeBrandList | 否 | {} | 品牌好货品牌列表 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1800608 | 暂无站外分销推广权限 |
| 21 | 参数不合法 |

---

## open.distribution.cps.promotion.brand.theme.item.list
**获取品牌好货品牌商品**

平台运营人员根据专题模块属性不同，人工招商后，配置的商品

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| themeId | Long | 否 | 34567 | 专题ID |
| orderBy | Integer | 否 | 1 | 排序指标 |
| pcursor | String | 否 | 4 | 游标 |
| subThemeId | Long | 否 | 345679 | 子主题ID |
| searchSka | Integer | 否 | 1 | 优先展示（0：正常展示；1：优先展示SKA；2：优先展示非SKA） |
| brandId | Long | 否 | 345678 | 品牌ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | BrandItemList | 否 | {} | 商品信息 |

---

## open.distribution.cps.promotion.brand.theme.list
**获取品牌好货专题列表**

平台运营人员根据专题模块属性不同，人工招商后，配置的商品

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 用户

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 响应码 |
| error_msg | String | 否 | success | 响应信息 |
| data | BrandThemeInfo | 否 | {} | 品牌好货响应信息 |

---

## open.distribution.cps.promotion.reco.topic.info
**获取推荐专题详细信息**

平台通过商品近期表现，多维度全方面评估后适宜不同属性模块的推荐商品

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| topicId | Long | 否 | 2 | 专题ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | RecoTopicInfo | 否 | {} | 推荐专题详细信息 |

---

## open.distribution.cps.promotion.reco.topic.item.list
**获取推荐专题商品列表**

平台通过商品近期表现，多维度全方面评估后适宜不同属性模块的推荐商品

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| themeId | Long | 否 | 2 | 子主题ID |
| pcursor | String | 否 | 10 | 游标 |
| topicId | Long | 是 | 8 | 推荐专题ID |
| channelId | Long | 否 | 99 | 频道ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | RecoTopicItemListInfo | 否 | {} | 推荐专题商品列表 |

---

## open.distribution.cps.promotion.reco.topic.list
**获取推荐专题列表**

平台通过商品近期表现，多维度全方面评估后适宜不同属性模块的推荐商品

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 用户

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | RecoTopic[] | 否 | [] | 推荐专题列表 |

---

## open.distribution.cps.promotion.reco.topic.seller.list
**获取推荐专题商家列表**

平台通过商品近期表现，多维度全方面评估后适宜不同属性模块的推荐商品

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| themeId | Long | 否 | 1 | 子主题ID |
| pcursor | String | 否 | 10 | 游标 |
| topicId | Long | 否 | 8 | 主题ID |
| channelId | Long | 否 | 99 | 频道ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | RecoTopicSellerList | 否 | {} | 商家信息 |

---

## open.distribution.cps.promotion.theme.entrance.list
**获取站外分销专题列表**

平台运营人员根据专题模块属性不同，人工招商后，配置的商品

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 用户

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | ThemeInfo[] | 否 | [] | 专题信息列表 |

---

## open.distribution.cps.promtion.theme.item.list
**获取专题商品列表**

平台运营人员根据专题模块属性不同，人工招商后，配置的商品

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| themeId | Long | 是 | 34143 | 专题ID |
| subThemeId | Long | 否 | 2435 | 子主题ID |
| pcursor | String | 否 | 1 | 游标 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | PromotionItemInfo[] | 否 | [] | 专题商品列表 |
| pcursor | String | 否 | 1 | 游标 |

---

## open.distribution.distribution.plan.add.promoter
**分销计划新增达人佣金**

分销计划新增达人佣金

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 达人

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| promoterId | List<Long> | 是 | [5002948,4002948] | 达人列表 |
| commissionRate | Integer | 是 | 20 | 佣金率（百分比：如20就是代表20%） |
| planId | Long | 是 | 2222 | 计划ID |
| operator | String | 否 | 操作人 | 操作人 |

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
| 1800551 | 佣金ID参数不合法 |
| 1800553 | 佣金ID长度不能超过100 |
| 1800501 | 请求参数不能为空 |
| 1800547 | 单次请求达人数量太多 |
| 1800544 | 达人不存在 |
| 1800556 | 非法的计划类型 |

---

## open.distribution.distribution.plan.delete.promoter
**删除达人**

删除达人

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 达人

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| commissionId | List<Long> | 是 |    [5002948,4002948] | 佣金ID |
| operator | String | 否 | 操作人 | 操作人 |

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
| 1800551 | 佣金ID参数不合法 |
| 1800553 | 佣金ID长度不能超过100 |
| 1800501 | 请求参数不能为空 |
| 1800502 | 商家ID错误 |
| 1800551 | 佣金ID参数不合法 |
| 22216 | 没有操作权限 |
| 22104 | 达人不存在 |
| 22013 | 分销计划不存在 |
| 22022 | 计划的类型不匹配 |
| 22237 | 该商品已处于锁定状态，无法操作 |
| 1800701 | 商家删除子商品信息失败 |

---

## open.distribution.investment.activity.adjustActivityPromoter
**增减招商活动达人信息**

增减招商活动达人信息

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| promoterId | List<Long> | 是 | [11,22,33] | 达人ID列表 |
| activityId | Long | 是 | 34262721 | 活动ID |
| operatorType | Integer | 是 | 1 | 操作类型 1-增加；2-删减 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| code | String | 否 | S-0001-0001 | 服务响应码 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 810013 | 修改达人操作不被允许 |
| 80022 | 没有当前活动操作权限 |
| 80002 | 当前活动状态不允许修改达人信息 |
| 810011 | 活动商品已参与二级团长活动，请退出后再增删达人 |

---

## open.distribution.investment.activity.invalid.item.list
**招商活动失效商品列表**

招商活动失效商品列表

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| offset | String | 是 | 0 | 偏移量 |
| itemId | Long | 否 | 12345 | 商品id（可用于搜索） |
| activityId | Long | 否 | 12345 | 活动id（可用于搜索） |
| limit | Integer | 是 | 10 | 分页数（不超过20） |
| closeType | Integer | 否 | 0 | 失效类型（0-全部，1-商品下架，2-商家取消合作，4-团长取消合作） |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | InvalidInfoDTO | 否 | {} | 失效商品数据 |

---

## open.distribution.investment.activity.item.detail
**招商活动商品详情接口**

招商活动商品详情接口

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | List<Long> | 是 | [21,21] | 商品idList |
| activityId | Long | 是 | 1323 | 活动id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | List<DistributeActivityItemDetailInfoVO> | 否 | [] | 招商活动商品详情列表 |

---

## open.distribution.investment.activity.item.token.create
**获取活动商品分享口令**

获取活动商品分享口令

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 1234555678 | 商品id |
| activityId | Long | 是 | 1234555678 | 当前活动id |
| preActivityId | Long | 否 | 1234555678 | 一级活动id（二级团商品必填） |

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
| shareToken | String | 否 | ￥**#商品名称 | 商品分享口令 |
| itemSearchToken | String | 否 | LEADER_OTkzODI0NTE3M18 | 商品搜索口令 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 参数错误 |
| 80002 | 活动状态不为推广中 |
| 22212 | 商品的团长不为当前用户 |
| 22223 | 招商活动商品状态异常 |
| 24420 | 活动类型错误，活动商品链接生成失败 |

---

## open.distribution.investment.activity.open.close
**团长关闭招商活动**

团长关闭招商活动

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| activityId | Long | 是 | 123456 | 活动ID |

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
| 80001 | 没有招商团长权限 |
| 80006 | 招商活动信息查询失败 |
| 80022 | 没有当前活动操作权限 |
| 80002 | 招商活动状态不匹配 |
| 80004 | 招商活动状态变更失败 |

---

## open.distribution.investment.activity.open.create
**团长创建招商活动接口**

通过这个接口团长可以创建招商活动

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| activityRuleSet | InvestmentActivityRuleSet | 否 | {} | 招商活动规则信息 |
| activityEndTime | Long | 否 | 14314532542 | 活动结束时间（毫秒） |
| activityType | Integer | 否 | 1 | 活动类型（1：普通活动；2：专属活动；3：合作招商；5快手优选） |
| activityExclusiveUser | List<String> | 否 | [] | 专属达人ID列表（专属活动达人id和达人快手号任选进行填写） |
| activityBeginTime | Long | 否 | 12345675657 | 活动开始时间（毫秒） |
| activityStatus | Integer | 否 | 1 | 活动状态 |
| activityTitle | String | 否 | 测试活动 | 活动标题 |
| activityExclusiveUserKwaiId | List<String> | 否 | [] | 专属达人快手号列表（专属活动达人id和达人快手号任选进行填写） |
| preExclusiveActivitySignType | Integer | 否 | 0 | 0,1-不允许其他团长报名专属活动， 2-全部团长可报， 3-指定团长可报 |
| preActivityUser | List<Long> | 否 | [] | 专属活动设置为指定团长可报名时，填写该字段上传团长ID。 |
| mobilePhone | String | 否 | 13312341234 | 活动联系人手机号 |
| wechat | String | 否 | test1234 | 活动联系人微信号 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | Long | 否 | 456789 | 活动ID |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 80015 | 招商活动起止时间超出限制(至多730天) |
| 80012 | 招商活动营销要求信息不能为空 |
| 80024 | 招商活动类目数量超出限制，需减少活动类目数量 |
| 80013 | 招商活动营销佣金超出限制(默认90%) |
| 80001 | 没有招商团长权限 |
| 80018 | 招商活动标题不允许重复 |
| 80003 | 创建招商活动失败 |

---

## open.distribution.investment.activity.open.delete
**团长删除招商活动**

团长删除招商活动

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| activityId | Long | 否 | 234567 | 活动ID |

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

## open.distribution.investment.activity.open.info
**获取活动详情**

获取活动详情

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| activityId | Long | 是 | 23489 | 活动ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | InvestmentActivityInfoOpenResponse | 否 | {} | 招商活动信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 80006 | 招商活动信息查询失败 |
| 80007 | 招商活动用户信息不存在 |

---

## open.distribution.investment.activity.open.item.audit
**团长审核活动报名商品**

团长审核活动报名商品

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemAuditStatus | Integer | 是 | 2 | 审核状态，2通过，3拒绝 |
| itemId | List<Long> | 否 | [] | 商品ID列表（已废弃） |
| activityId | Long | 是 | 23456 | 活动ID |
| auditItem | List<ItemAuditDTO> | 否 | [] | 审核商品信息 |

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

## open.distribution.investment.activity.open.item.list
**团长招商活动已报名商品列表**

团长招商活动已报名商品列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemAuditStatus | Integer | 否 | 1 | 商品审核状态 |
| categoryId | Long | 否 | 12345 | 类目ID |
| offset | Integer | 否 | 20 | 分页偏移量（limit字段整数倍） |
| itemId | Long | 否 | 54434567543 | 商品ID |
| activityId | Long | 是 | 12345 | 活动ID |
| limit | Integer | 是 | 10 | 每页数量 |
| distributeSellerId | Long | 否 | 4565432456 | 卖家ID |
| itemTitle | String | 否 | 商品A | 商品标题 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | InvestmentActivityItemOpenResult | 否 | {} | 响应信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 80010 | 招商活动商品查询失败 |
| 1800565 | 招商活动商品数量超出限制 |
| 21 | 团长权限校验失败 |

---

## open.distribution.investment.activity.open.list
**团长查询招商活动列表**

团长查询招商活动列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| offset | Integer | 否 | 10 | 查询偏移量（limit字段整数倍） |
| activityType | Integer | 否 | 1 | 活动类型（1：普通活动；2：专属活动；3：合作招商） |
| limit | Integer | 是 | 20 | 每页活动数量 |
| activityId | Long | 否 | 23456 | 活动ID |
| channelId | List<Long> | 否 | [] | 频道ID |
| activityStatus | Integer | 否 | 1 | 活动状态 |
| activityTitle | String | 否 | 活动标题 | 活动标题 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | InvestmentActivityInfoResult | 否 | {} | 请求结果 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 800026 | 招商活动列表分页数太大 |
| 80006 | 招商活动信息查询失败 |

---

## open.distribution.investment.activity.open.promotion.effect
**招商活动推广效果**

招商活动推广效果

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| pageCursor | Integer | 否 | 2 | 分页游标 |
| itemId | Long | 否 | 234543 | 商品ID |
| activityId | Long | 是 | 654 | 活动ID |
| endTime | Long | 否 | 567654332456 | 结束时间 |
| itemTitle | String | 否 | 商品A | 商品标题 |
| pageSize | Integer | 是 | 20 | 每页大小 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | DistributeCpsInvestItemView | 否 | {} | 响应数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 24417 | 招商活动商品数量有误 |

---

## open.distribution.investment.activity.queryExclusivePromoterInfo
**查询专属活动达人信息**

查询专属活动达人信息

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| offset | Integer | 是 | 0 | 分页偏移量 |
| activityId | Long | 是 | 317400724 | 活动ID |
| limit | Integer | 是 | 10 | 分页限制 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | ActivityExclusivePromoterDataDTO | 否 | {   "exclusivePromoterCount": 1,   "promoterUserInfo": [     {       "userId": 1,       "userName": "",       "headUrl": "http://xxx.png"     }   ] } | 达人信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 80022 | 没有当前活动操作权限 |
| 810014 | 查询参数错误 |

---

## open.distribution.investment.my.create.activity.list
**查询我发起的招商活动**

(团长使用)查询我发起的招商活动

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| offset | Integer | 是 | 0 | 偏移量 |
| limit | Integer | 否 | 10 | 分页数 |
| activityType | Integer | 否 | 1 | 活动类型（1：普通活动；2：专属活动；3：合作招商） |
| activityId | Integer | 否 | 123213313 | 活动ID |
| activityStatus | Integer | 否 | 1 | 活动状态 1-未发布，2-已发布，3-推广中，4-活动失效 |
| activityTitle | String | 否 | "test" | 活动标题 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | MyCreateActivityListResult | 否 | {} | 招商数据 |

---

## open.distribution.investment.sample.promoter.data
**团长查询寄样商品达人上架及挂车数据**

团长查询寄样商品达人上架及挂车数据

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| promoterId | Long | 是 | 2222222 | 达人id |
| itemId | Long | 是 | 1234555678 | 商品id |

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
| data | SampleItemPromoterDataDTO | 否 | {} | 团长寄样商品达人上架及挂车数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1900510 | 参数异常 |
| 24013 | 没有团长权限 |

---

## open.distribution.item.selection.add.url
**获取选品库页**

获取选品库页：生成的链接 需在登录状态下才能直接打开（或者生成二维码的方式，用户用快手app 扫描进去）

- 请求方式: `GET`
- 版本: 1
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 430759482266 | 快手商品id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | 没有权限 | 子返回信息 |
| result | Number | 否 | 1 | 返回码 1成功 |
| error_msg | String | 否 | 没有权限 | 返回码描述 |
| data | MerchantDistributionItemSelectionAddUrlData | 否 | {} | 返回数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 22 | 没有权限 |
| 11 | 服务端错误 |
| 22034 | 商品不存在 |

---

## open.distribution.item.shelf.add.url
**获取新增商品页**

获取新增商品页

- 请求方式: `GET`
- 版本: 1
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemKey | String | 是 | https://shop19301773.m.youzan.com/wscgoods/detail/3ewp8e4gcyfdx | 商品唯一标识（商品链接、口令、商品id等） |
| title | String | 否 | 商品标题测试 | 商品标题,若设置会使用设置值，若不设置取商品链接里头的信息 |
| category | List<CategoryInfo> | 否 | [] | 商品对应快手商品类目信息，按照一级类目、二级类目...末级类目的顺序填写 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | 没有权限 | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 1成功 |
| error_msg | String | 否 | 没有权限 | 返回码描述 |
| data | MerchantDistributionItemShelfAddUrlData | 否 | {} | 返回数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 22 | 没有权限 |
| 11 | 服务端错误 |

---

## open.distribution.kwaimoney.authority.cursor.list
**站外推广达人列表**

获取有权限或者曾经有权限的站外推广达人列表(游标方式)

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 快赚客

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| limit | Integer | 是 | 50 | 单次请求上限 |
| pcursor | String | 否 | no_more | 位点游标(下一次请求透传，返回"nomore"标识为结束) |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 返回码详细信息 |
| data | PromoterOutsideAuthorityData | 否 | {} | 返回详细数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1800608 | 暂无站外分销推广权限 |

---

## open.distribution.kwaimoney.item.batch.cursor.list
**批量获取站外推广需求商品信息**

批量获取站外推广需求商品信息

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 快赚客

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| id | List<Long> | 是 | [1,2,3] | 需求id列表 |
| promoterId | Long | 是 | 1 | 达人id |
| pcursor | String | 否 | 50 | 分销订单位点游标(下一次请求透传，返回"nomore"标识为结束) |
| limit | Integer | 是 | 50 | 单次请求限制条数 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回值 |
| error_msg | String | 否 | SUCCESS | 返回值详情 |
| data | PromoterOutsideItemData | 否 | {} | 数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 22305 | 单次批量请求数量过多 |
| 1800608 | 暂无站外分销推广权限 |

---

## open.distribution.kwaimoney.live.item.list
**获取达人直播间小黄车上的商品列表**

获取达人直播间小黄车商品列表。
1.达人必须设有有效的站外直播推广需求
2.达人未直播则返回空列表
3.同时返回分销商品和自建商品

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 快赚客

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| promoterId | Long | 是 | 123 | 达人ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | PromoterOutsideLiveItemData | 否 | {} | 数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1800608 | 暂无站外分销推广权限 |
| 1800611 | 当前时间无直播推广计划 |
| 1800612 | 用户未开启直播或无挂车商品 |

---

## open.distribution.kwaimoney.preheat.work.link
**获取推广需求的预热作品链接信息**

获取推广需求的预热作品链接信息

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 快赚客

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| preheatWorkId | Long | 是 | 1 | 预热作品id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回值 |
| error_msg | String | 否 | SUCCESS | 返回值详情 |
| data | PromoterPreheatWorkExternalLinkDto | 否 | {} | 数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1800608 | 暂无站外分销推广权限 |

---

## open.distribution.kwaimoney.requirement.batch.cursor.list
**批量达人的站外推广需求列表**

批量获取达人的站外推广需求列表，两种用法：
1.queryBeginTime和queryEndTime置空，查询当前生效的需求。注意，在分页场景下每页请求对“当前”的定义不一定一致。
2.若queryBeginTime为空，则查询queryEndTime时生效的需求。若queryBeginTime不为空，则查询在queryBeginTime到queryEndTime时间段内发生变动的需求。注意这种方式两次查询的数据可能有重复，需要对数据做幂等处理

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 快赚客

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| promoterId | List<Long> | 是 | [1,2] | 达人id列表 |
| queryEndTime | Long | 否 | 0 | 收集到指定时间的变动 |
| limit | Integer | 是 | 50 | 单次查询限额 |
| pcursor | String | 否 | 0 | 游标(下一次请求透传，返回"nomore"标识为结束) |
| queryBeginTime | Long | 否 | 0 | 上次同步任务的queryEndTime，如果是首次同步，置空。注意不是前个分页请求的queryEndTime |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回值 |
| error_msg | String | 否 | SUCCESS | 返回值详情 |
| data | GetPromoterOutsideLiveData | 否 | {} | 数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1800608 | 暂无站外分销推广权限 |
| 22305 | 批量请求数量过多 |

---

## open.distribution.kwaimoney.requirement.cursor.list
**单个达人的站外推广需求列表**

获取单个达人的站外推广需求列表，两种用法：
1.queryBeginTime和queryEndTime置空，查询当前生效的需求。注意，在分页请求场景下每个分页请求对“当前”的定义不一定一致。
2.若queryBeginTime为空，则查询queryEndTime时生效的需求。若queryBeginTime不为空，则查询在queryBeginTime到queryEndTime时间段内发生变动的需求。注意这种方式两次查询的数据可能有重复，需要对数据做幂等处理

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 快赚客

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| promoterId | Long | 是 | 1 | 达人id |
| queryEndTime | Long | 否 | 1614163937139 | 收集到指定时间的变动 |
| limit | Integer | 是 | 50 | 限制条数 |
| pcursor | String | 否 | 0 | 游标(下一次请求透传，返回"nomore"标识为结束) |
| queryBeginTime | Long | 否 | 1614163937135 | 上次同步任务的queryEndTime，如果是首次同步，置空。注意不是前个分页请求的queryEndTime |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 返回值详情 |
| data | GetPromoterOutsideLiveData | 否 | {} | 返回数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1800608 | 暂无站外分销推广权限 |

---

## open.distribution.pid.bind.url
**获取绑定pid页**

获取绑定pid页

- 请求方式: `GET`
- 版本: 1
- 授权角色: 用户

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | 没有权限 | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 1成功 |
| error_msg | String | 否 | 没有权限 | 返回码描述 |
| data | MerchantDistributionPidBindUrlData | 否 | {} | 返回数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 22 | 没有权限 |
| 11 | 服务端错误 |

---

## open.distribution.plan.commission.query
**查询计划佣金信息**

查询计划佣金信息

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| planId | Long | 是 | 4545703 | 计划ID |
| pcursor | String | 否 | 20 | 查询游标，初始传空字符或"0" |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 返回结果描述 |
| data | PlanCommissionData | 否 | {   "planCommission": [     {       "commissionId": "4795928",       "sellerId": "1469752928",       "promoterId": "0",       "type": 1,       "rate": 90,       "investmentPromotionRate": 0,       "status": 1,       "createTime": "1605064840371",       "updateTime": "1605064840371",       "planId": "4794928"     },     {       "commissionId": "4798928",       "sellerId": "1469752928",       "promoterId": "1850353948",       "type": 2,       "rate": 10,       "investmentPromotionRate": 0}]} | 返回数据 |

---

## open.distribution.plan.create
**创建分销计划**

创建分销计划

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| planCreateType | String | 是 | ITEM_NORMAL | 计划创建类型，ITEM_NORMAL-商品普通计划；ITEM_EXCLUSIVE-商品专属计划；ITEM_ORIENTATION-商品定向计划 |
| normalPlanParam | ItemNormalPlanParam | 否 | {   "itemIds": [     113127064703,     8185703   ],   "commissionRate": 20 } | 创建商品普通计划参数，planCreateType为ITEM_NORMAL时必传 |
| exclusivePlanParam | ItemExclusivePlanParam | 否 | {   "itemIds": [     113127064703,     8185703   ],   "promoterIds": [     878977703,     1551969592   ],   "commissionRate": 20 } | 创建商品专属计划参数，planCreateType为ITEM_EXCLUSIVE时必传 |
| orientationPlanParam | ItemOrientationPlanParam | 否 | {   "itemIds": [     113127064703,     8185703   ],   "promoterIds": [     878977703,     1551969592   ],   "commissionRate": 20 } | 创建商品定向计划参数，planCreateType为ITEM_ORIENTATION时必传 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 返回码描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1800500 | 系统错误 |
| 1800502 | 商家ID错误 |
| 1800520 | 创建计划类型错误 |
| 1800522 | 创建计划商品不能为空 |
| 1800523 | 没有商品操作权限 |
| 1800524 | 创建商品普通计划失败 |
| 1800525 | 未识别该计划创建类型 |
| 1800527 | 单次请求商品数量太多 |
| 1800543 | 佣金比例不合法 |
| 1800545 | 不支持商家推广自身商品 |
| 1800547 | 单次请求达人数量太多 |
| 1800541 | 创建普通计划参数不能为空 |
| 1800542 | 创建定向/专属计划参数不能为空 |
| 1800526 | 达人ID不能为空 |
| 1800544 | 达人不存在 |
| 22008 | 佣金率超过有效范围 |
| 22002 | 没有分销权限 |
| 22007 | 商品已经存在普通分销计划 |
| 22237 | 该商品已处于锁定状态，无法操作 |
| 22074 | 该商品已经存在专属计划，不可创建普通计划 |
| 22075 | 该商品已经在专属招商活动中，不可创建普通计划 |
| 22036 | 已经达到最大计划数 |
| 22001 | 部分商品不存在 |
| 22003 | 商品状态无效 |
| 22004 | 商品不在售 |
| 22020 | 商品价格为空 |
| 22216 | 没有操作权限 |
| 22233 | 非法数值，您为京东商家，只能设置0佣金 |
| 22073 | 特殊类目弹窗控制 |
| 22072 | 根据平台要求，支持货到付款的商品禁入快分销 |
| 22085 | 粉丝团专属商品，只能创建专属计划 |
| 22005 | 部分普通分销计划创建失败 |
| 22006 | 批量保存普通分销计划全部失败 |
| 22216 | 没有操作权限 |
| 22104 | 达人不存在 |
| 22086 | 粉丝团专属商品专属计划的佣金率必须为0 |
| 22087 | 粉丝团专属品仅支持专属计划推广，暂时无法开启推广计划 |
| 22085 | 粉丝团专属商品，只能创建专属计划 |
| 1800704 | 暂不支持批量设置子商品信息 |
| 1800700 | 商家操作子商品信息失败 |
| 21 | 参数错误 |
| 22002 | 没有分销权限 |
| 22013 | 分销计划不存在 |

---

## open.distribution.plan.query
**查询商品计划信息**

查询商品计划信息

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 8017703 | 商品ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 返回码描述 |
| data | DistributePlanView | 否 | {             "planId": "4545703",             "itemId": "8017703",             "commissionRate": 50,             "planStatus": 2,             "planType": 1,             "createTime": "1604496584196",             "updateTime": "1604890212756"         } | 返回数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1800500 | 系统错误 |
| 1800501 | 请求参数不能为空 |
| 1800502 | 商家ID错误 |
| 1800528 | 商品ID错误 |
| 1800523 | 没有商品操作权限 |

---

## open.distribution.plan.update
**更新分销计划**

特殊说明：
1.开启分销计划的前提是需要该计划处在关闭的状态下，并且商品处于上架状态才可以开启；
2.普通计划、商品定向计划、店铺定向计划：开启状态下，下调佣金率次日0点生效，在23:50-24:00期间，不允许下调佣金率；
3.如果接口调用不成功，都有具体的详细的业务报错信息。

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| planId | Long | 是 | 4545703 | 计划ID |
| updateType | String | 是 | UPDATE_PLAN_STATUS | 更新的信息类型，UPDATE_PLAN_STATUS-更新计划状态；UPDATE_NORMAL_COMMISSION-更新普通计划佣金；UPDATE_ORIENTATION_COMMISSION-更新计划定向/专属佣金 |
| updatePlanStatusParam | UpdatePlanStatusParam | 否 | {   "planId": 4545703,   "status": 1 } | updateType为UPDATE_PLAN_STATUS时必传 |
| updateNormalCommissionParam | UpdateNormalCommissionParam | 否 | {   "planId": 4545703,   "commissionRate": 20 } | updateType为UPDATE_NORMAL_COMMISSION时必传 |
| updateOrientationCommissionParam | UpdateOrientationCommissionParam | 否 | {   "commissionId": 4546703,   "commissionRate": 20 } | updateType为UPDATE_ORIENTATION_COMMISSION时必传 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 返回码描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1800500 | 系统错误 |
| 1800534 | 未识别该计划更新类型 |
| 1800535 | 待更新状态错误 |
| 1800536 | 更新计划信息失败 |
| 1800538 | 没有权限更新计划 |
| 1800501 | 请求参数不能为空 |
| 1800504 | 参数为空 |
| 1800529 | 计划ID错误 |
| 1800543 | 佣金比例不合法 |
| 1800537 | 计划不存在 |
| 1800539 | 当前计划不是商品普通计划 |
| 1800540 | 计划无佣金信息 |
| 22013 | 分销计划不存在 |
| 22033 | 开启普通计划由于有未上架商品失败 |
| 22237 | 该商品已处于锁定状态，无法操作 |
| 22074 | 该商品已经存在专属计划，不可创建普通计划 |
| 22075 | 该商品已经在专属招商活动中，不可创建普通计划 |
| 22216 | 没有操作权限 |
| 22073 | 特殊类目弹窗控制 |
| 22072 | 根据平台要求，支持货到付款的商品禁入快分销 |
| 1800701 | 商家删除子商品信息失败 |
| 22233 | 非法数值，您为京东商家，只能设置0佣金 |
| 22086 | 粉丝团专属商品专属计划的佣金率必须为0 |
| 22087 | 粉丝团专属品仅支持专属计划推广，暂时无法开启推广计划 |
| 22009 | 更新分销计划状态部分失败 |
| 22010 | 更新分销计划状态全部失败 |
| 1800603 | 商品ID不能为空 |
| 22090 | 粉丝团专属计划开启、先需要转化成官方精选达人 |
| 22085 | 粉丝团专属商品，只能创建专属计划 |
| 22110 | 计划非关闭 |
| 22105 | 开启计划由于有未上架商品失败 |
| 22021 | 计划非推广中 |
| 21 | 参数错误 |
| 22014 | 佣金不存在 |
| 22022 | 计划推广中,请关闭后再修改 |
| 22026 | 通过id更新佣金部分失败 |
| 22025 | 通过id更新佣金全部失败 |
| 22012 | 更新分销计划佣金全部失败 |
| 22011 | 更新分销计划佣金部分失败 |
| 1800559 | 该计划类型暂不支持通过api接口添加，请到APP端更改 |
| 1800560 | 计划开启状态下，23:50-24:00期间不允许下调佣金率 |

---

## open.distribution.promote.update
**更新推广计划状态**

更新推广计划状态

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| commissionId | List<Long> | 是 |    [5002948] | 佣金id |
| status | Integer | 是 | 1 | 更改状态 1开启 3关闭 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回值 |
| error_msg | String | 否 | SUCCESS | 描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1800551 | 佣金ID参数不合法 |
| 1800552 | 更改推广状态失败 |
| 1800553 | 佣金ID长度不能超过100 |
| 1800535 | 待更新状态错误 |

---

## open.distribution.public.category.list
**类目信息列表**

获取分销商品类目信息

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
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
| data | DistributeWholeCategoryViewData[] | 否 | [] | 类目信息列表 |

---

## open.distribution.query.selection.item.detail
**查询选品库商品详情**

查询选品库商品详情

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | List<Long> | 是 | [1100] | 商品ID集合 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功、24101商品不存在或已下线、24102分销计划不存在或已关闭 |
| error_msg | String | 否 | success | 错误信息 |
| itemList | List<DistributeSelectionItemVO> | 否 | [] | 商品列表 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 24101 | 商品不存在或已下线 |
| 24102 | 分销计划不存在或已关闭 |

---

## open.distribution.second.action.apply.again.investment.activity
**商品取消合作后，再次报名(二级团长业务)**

商品取消合作后，再次报名，此接口只能以之前报名的费率重新报名，若要修改报名费率，请先使用修改商品报名服务费率接口修改，在使用该接口再次报名

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| investmentPromotionRate | Integer | 否 | 200 | 服务费率，千分制 |
| cooperationEndTime | Long | 否 | 1735142399999 | 商品合作结束时间 |
| itemId | Long | 是 | 123 | 商品ID |
| cooperationStartTime | Long | 否 | 1732982400000 | 商品合作开始时间 |
| activityId | Long | 是 | 123 | 报名的二级活动ID |
| preActivityId | Long | 是 | 123 | 该商品上一级活动ID |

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

## open.distribution.second.action.apply.investment.activity
**一级团长报名招商活动**

一级团长报名招商活动

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long[] | 是 | [] | 商品ID数组 |
| activityId | Long | 是 | 1231242 | 报名的活动ID |
| preActivityId | Long | 是 | 1124214 | 该商品上一级活动ID |
| investmentPromotionRate | Integer | 是 | 100 | 服务费率，千分制 100->10%，报名的服务费率不能低于当前报名活动的最低要求服务费率，不能大于该商品一级活动的服务费率 |
| cooperationStartTime | Long | 是 | 1689782400000 | 合作开始时间，会根据当前时间、一级商品时间和二级活动时间动态调整 |
| cooperationEndTime | Long | 是 | 1702781859000 | 合作结束时间，在一级商品时间范围内 |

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

## open.distribution.second.action.cancel.cooperation
**一级团长取消某商品的推广**

一级团长取消某商品的推广

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 3213214 | 商品ID |
| activityId | Long | 是 | 122132 | 报名的活动ID |
| preActivityId | Long | 是 | 123213 | 该商品上一级活动ID |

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

## open.distribution.second.action.edit.apply.investment.activity
**[已废弃]修改商品报名服务费率**

修改商品报名服务费率，该接口用于一级团长报二级团长时，修改服务费率。

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 123344 | 商品ID |
| activityId | Long | 是 | 123545 | 报名的二级活动ID |
| preActivityId | Long | 是 | 545455 | 该商品上一级活动ID |
| itemCommissionRate | Integer | 否 | 100 | (扩展需要，目前无作用)佣金费率，千分制，100->10% |
| investmentPromotionRate | Integer | 是 | 100 | 服务费率，千分制100->10%，服务费率不能小于当前报名二级活动要求的最低服务费率，不能大于该商品的一级活动服务费率 |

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

## open.distribution.second.action.handle.cooperation
**二级团长审核一级团长对某商品取消推广**

二级团长审核一级团长对某商品取消推广的申请

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 21312412 | 商品ID |
| firstActivityUserId | Long | 否 | 12341244 | 提出申请的一级团长的ID |
| activityId | Long | 是 | 312124124 | 报名的二级活动ID |
| preActivityId | Long | 是 | 312312421 | 该商品上一级活动ID |
| itemAction | Integer | 是 | 4 | 商品操作：在此接口中只能填4与5 4-不同意取消推广 5-同意取消推广 |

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

## open.distribution.second.allow.investment.activity.item.list
**一级团长查看能够报名招商活动的商品**

一级团长查看能够报名指定ID招商活动的商品

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemTitle | String | 否 | 213 | 商品标题 |
| itemId | Long | 否 | 123 | 商品ID |
| offset | Integer | 是 | 123 | 游标 |
| limit | Integer | 是 | 123 | 页大小 |
| activityId | Long | 是 | 123 | 活动ID |
| itemAuditStatus | Integer | 否 | 123 | 预留字段，忽略 |
| categoryId | Integer | 否 | 123 | 预留字段，忽略 |
| queryScene | Integer | 否 | 123 | 预留字段，忽略 |
| itemIds | Long[] | 否 | [] | 预留字段，忽略 |
| preActivityUserId | Long | 否 | 123 | 预留字段，忽略 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | ActivityItemListInfoResult | 否 | {} | 返回数据 |

---

## open.distribution.second.apply.investment.activity.item.list
**一级团长查看报名其它招商活动的商品**

一级团长查看自己报名其它招商活动的商品

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemTitle | String | 否 | 618招商 | 预留字段，忽略 |
| itemId | Long | 否 | 12321412 | 商品ID |
| itemAuditStatus | Integer | 否 | 1 | 预留字段，忽略 |
| categoryId | Long | 否 | 2828 | 预留字段，忽略 |
| activityUserId | Long | 否 | 1123123 | 预留字段，忽略 |
| source | Integer | 是 | 0 | 用户源 0——团长，1——商家，该接口为团长专用接口，强制填参数0，传其它参数返回结果无权限 |
| queryScene | Integer | 否 | 1 | 查询场景(扩展使用，无效参数) |
| itemIds | Long[] | 否 | [] | 预留字段，忽略 |
| preActivityUserId | Long | 否 | 21312412 | 预留字段，忽略 |
| offset | Integer | 是 | 0 | 游标 |
| limit | Integer | 是 | 2 | 页大小 |
| activityId | Long | 是 | 12312414 | 活动ID |
| updateTimeBegin | Long | 否 | 1704038431606 | 更新时间范围-起始时间，和updateTimeEnd配合使用，都为0或者都大于0 |
| updateTimeEnd | Long | 否 | 1704038431606 | 更新时间范围-结束时间，和updateTimeBegin配合使用，都为0或者都大于0 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | ActivityItemListInfoResult | 否 | {} | 返回数据 |

---

## open.distribution.second.apply.investment.activity.list
**一级团长查看自己报名的招商活动列表**

一级团长查看自己报名的招商活动列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 团长

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| activityType | Integer | 是 | 1 | 活动类型 1-普通，2-专属 |
| offset | Integer | 是 | 0 | 游标 |
| limit | Integer | 是 | 1 | 页大小 |
| activityId | Long | 否 | 1232344 | 活动ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | InvestmentActivityInfoResult | 否 | {} | 数据 |

---

## open.distribution.second.investment.activity.list
**一级团长可报名的招商活动列表**

(二级团长业务)一级团长可报名的招商活动列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| investmentSource | Integer | 是 | 0 | 用户源 0-团长，1-商家。该接口为团长专用接口，强制填参数0，其它参数返回无权限提示。 |
| activityTitle | String | 否 | 31231 | 预留字段，忽略 |
| activityType | Integer | 是 | 1 | 活动类型 1-普通活动，2-专属活动。 |
| activityStatus | Integer | 否 | 1 | 预留字段，忽略 |
| channelId | Long[] | 否 | [] | 前台类目集合 |
| offset | Integer | 是 | 0 | 游标 |
| limit | Integer | 是 | 20 | 页大小 |
| activityId | Long | 否 | 12434235 | 活动ID |
| createActivityUserId | Long | 否 | 2131244 | 创建该活动的团长ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | InvestmentActivityInfoResult | 否 | {} | 数据 |

---

## open.distribution.selection.list
**达人货架商品列表**

达人货架商品列表查询接口

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 达人

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| pageSize | Integer | 是 | 20 | 每页数量，单页最大20 |
| pageNum | Integer | 是 | 1 | 页码，从1开始 |
| itemId | Long | 否 | 123 | 商品id，非必传 |
| isOnline | Integer | 是 | 1 | 是否查询上架列表，1-上架，0-下架 |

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
| data | List<ItemInfoForOpenApiDTO> | 否 | [] | 商品实体列表 |

---

## open.distribution.selection.offline
**达人货架商品下架**

达人货架商品下架，支持批量方式

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 达人

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | List<Long> | 是 | [123,456] | 商品ID列表，最多50个 |
| appName | String | 是 | xxx服务 | 开放平台appName，达人工作台的下架消息会使用此appName进行透出，请谨慎填写 |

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
| data | GatewayShelfOperationResponse | 否 | {} | 下架结果 |

---

## open.distribution.selection.pick
**添加选品到货架**

添加选品到货架，支持批量方式

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 达人

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemIds | List<Long> | 是 | [113214634948,8185703] | 商品ID列表 |
| itemActivity | List<ItemActivityDTO> | 否 | [{"item_id": "113214634948",       "pre_activity_id": "1343",       "activity_id": "3134"}] | 团长活动信息 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 返回码描述 |
| data | List<PickSelectionResult> | 否 | [   {     "itemId": 8185703,     "result": 1,     "errorMsg": "SUCCESS"   } ] | 添加结果详情 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1800500 | 系统错误 |
| 1800531 | 选货达人ID错误 |
| 1800532 | 选货商品不能为空 |
| 1800533 | 选品不存在 |
| 1800550 | 无有效PID，请先绑定PID |
| 1800501 | 请求参数不能为空 |
| 1800527 | 单次请求商品数量太多 |
| 1800544 | 达人不存在 |
| 1800558 | 上货架校验，请前往快手小店 快分销选品中心搜索商品，操作上货架 |

---

## open.distribution.seller.activity.apply
**商家报名招商活动**

商家报名招商活动

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| investmentPromotionRate | Integer | 是 | 300 | 团长服务费率(千分位) |
| itemId | List<Long> | 是 | [] | 商品ID列表 |
| activityId | Long | 是 | 2345654 | 活动ID |
| itemCommissionRate | Integer | 是 | 400 | 商品佣金率(千分位) |
| contactUserOpenType | List<Integer> | 否 | [1] | [1]代表展示团长, [1,2]代表展示团长+达人，规则设置不能单独展示达人 |
| baseOrderAmount | Integer | 是 | 10 | 基础支付单量 |
| cooperationStartTime | Long | 是 | 1697558400000 | 商品合作开始时间，默认取活动开始时间和当前时间的较大值 |
| cooperationEndTime | Long | 是 | 1697558400000 | 商品合作结束时间 |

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
| 80022 | 没有当前活动操作权限 |
| 80019 | 当前活动状态不能添加商品 |
| 80016 | 不允许申请自己发布的招商活动 |
| 22072 | 根据平台要求，支持货到付款的商品禁入快分销 |
| 80020 | 活动报名失败 |

---

## open.distribution.seller.activity.apply.cancel
**商家取消招商活动报名**

商家取消招商活动报名

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 12345432 | 商品ID |
| activityId | Long | 是 | 665434 | 活动ID |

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
| 0 | 取消报名失败 |

---

## open.distribution.seller.activity.apply.list
**商家已报名的团长招商活动列表**

商家已报名的团长招商活动列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| offset | Integer | 否 | 20 | 分页偏移量（limit整数倍） |
| activityType | Integer | 是 | 1 | 活动类型（1：普通活动；2：专属活动） |
| limit | Integer | 是 | 10 | 每页活动数量 |
| activityId | Long | 否 | 2345432 | 活动ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | InvestmentActivityInfoResult | 否 | {} | 响应信息 |

---

## open.distribution.seller.activity.item.list
**商家已报名某活动商品列表**

商家已报名某活动商品列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemAuditStatus | Integer | 否 | 1 | 商品审核状态 |
| categoryId | Long | 否 | 23454 | 类目ID |
| offset | Integer | 否 | 20 | 分页偏移量 |
| itemId | Long | 否 | 23456432 | 商品ID |
| activityId | Long | 是 | 34565432 | 活动ID |
| limit | Integer | 是 | 10 | 每页数量 |
| itemTitle | String | 否 | 商品A | 商品标题 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | InvestmentActivityItemOpenResult | 否 | {} | 响应信息 |

---

## open.distribution.seller.activity.open.info
**商家查询活动信息**

商家查询活动信息

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| activityId | Long | 是 | 45678765 | 活动ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | InvestmentActivityInfoOpenResponse | 否 | {} | 响应信息 |

---

## open.distribution.seller.activity.open.list
**商家获取团长招商活动列表**

商家获取团长招商活动列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| offset | Integer | 否 | 20 | 查询偏移量（limit整数倍） |
| activityType | Integer | 否 | 1 | 活动类型 |
| limit | Integer | 是 | 10 | 每页活动数量 |
| activityId | Long | 否 | 4569876 | 活动ID |
| channelId | List<Long> | 否 | [] | 频道ID |
| activityTitle | String | 否 | activity | 活动标题 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | InvestmentActivityInfoResult | 否 | {} | 活动信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 当前用户没有[分销商]权限，请先申请相关权限再操作 |
| 800026 | 招商活动列表分页数太大,请增加查询条件 |

---

## open.distribution.seller.activity.promotion.effect.item
**商家查询商品维度团长推广效果**

商家查询商品维度团长推广效果

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| pageCursor | Integer | 否 | 1 | 分页游标 |
| itemId | Long | 否 | 123432345 | 商品ID |
| activityId | Long | 是 | 454356 | 活动ID |
| endTime | Long | 否 | 1623456543456 | 结束时间 |
| itemTitle | String | 否 | 商品标题 | 商品标题 |
| pageSize | Integer | 是 | 20 | 每页大小 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | DistributeCpsInvestItemView | 否 | {} | 数据信息 |

---

## open.distribution.seller.activity.promotion.effect.summary
**卖家查看推广效果总览**

卖家查看推广效果总览

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| activityId | Long | 是 | 2345432 | 活动ID |
| endTime | Long | 否 | 164345654345 | 结束时间 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | DistributeCpsInvestBoardSummaryView | 否 | {} | 汇总信息 |

---

## open.distribution.seller.activity.queryExclusivePromoterInfo
**查询专属活动达人信息**

查询专属活动达人信息

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| offset | Integer | 是 | 0 | 分页偏移量 |
| activityId | Long | 是 | 317400724 | 活动ID |
| limit | Integer | 是 | 10 | 分页限制 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | ActivityExclusivePromoterDataDTO | 否 | {   "exclusivePromoterCount": 1,   "promoterUserInfo": [     {       "userId": 1,       "userName": "",       "headUrl": "http://xxx.png"     }   ] } | 达人信息 |
| code | String | 否 | S-009088-001 | 服务响应码 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 80022 | 没有当前活动操作权限 |
| 810014 | 查询参数错误 |

---

## open.distribution.seller.activity.usable.item
**商家可报名商品列表**

商家可报名商品列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| offset | Integer | 否 | 20 | 分页偏移量（limit整数倍） |
| itemId | Long | 否 | 53456435665 | 商品ID |
| activityId | Long | 是 | 4565435 | 活动ID |
| limit | Integer | 是 | 10 | 每页商品数量 |
| itemTitle | String | 否 | 商品A | 商品标题 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | UsableItemResponse | 否 | {} | 响应信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 80006 | 招商活动信息查询失败 |

---

## open.distribution.seller.sample.rule.save
**保存申样规则**

保存申样规则

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_distribution`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| rule | List<SampleItemRuleDto> | 否 | [] | 申样规则 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | List<Long> | 否 | [] | 设置成功的商品 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1800561 | 不支持该申样类型 |
| 1800562 | 履约指标参数有问题，检查下否传递了履约相关参数或者输入的履约指标是否符合要求 |
| 1800563 | 输入的履约指标参数不合法 |
| 1800564 | 至少设置一种履约指标 |

---

## open.seller.order.cps.detail
**获取分销订单详情**

获取分销订单详情，未付款订单无法从该接口获取

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order,merchant_distribution`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| distributorId | Number | 否 | 123 | 分销者ID |
| orderId | Number | 是 | 123 | 订单ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| data | MerchantCpsOrderInfoVO | 否 | {} | CPS订单详情 |
| error_msg | String | 否 | SUCCESS | 返回信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 11 | 系统异常 |
| 2 | 订单查询结果为空，请检查订单是否已支付 |

---

## open.seller.order.cps.list
**获取分销订单列表(游标方式)**

获取分销订单列表(游标方式)

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order,merchant_distribution`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| currentPage | Long | 否 | 1 | 当前页 |
| pageSize | Integer | 是 | 10 | 每页请求数量  最多一页80条 |
| sort | Integer | 否 | 1 | 1时间降序 2时间升序  默认降序 |
| queryType | Integer | 否 | 1 | 1按创建时间查找  2按更新时间查找  默认创建时间 |
| type | Integer | 否 | 1 | 订单状态，0未知 1 全部 2已付款 3 已收货 4 已结算5 已失效 |
| pcursor | String | 是 | 1588470900000_1 | 游标内容，第一次传空串，之后传上一次的pcursor返回值，若返回“nomore”则标识到底 |
| distributorId | Long | 否 | 123 | 分销者id |
| beginTime | Long | 是 | 1543817629000 | 订单生成时间的开始时间，单位毫秒，不能小于90天前，且需要小于结束时间 |
| endTime | Long | 是 | 1543817629000 | 订单生成时间的截止时间，单位毫秒，不能小于90天前，且与开始时间的时间范围不大于1天  (与开始时间的时间范围建议做成随时可配置，该范围可能在活动期间随时变化，比如变成小时级或者分钟级) |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| data | MerchantCpsOrderListDataVO | 否 | {} | cps订单列表 |
| error_msg | String | 否 | SUCCESS | 错误码描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 11 | 系统异常 |
| 1800910 | 最多可查询3天范围的订单 |

---
