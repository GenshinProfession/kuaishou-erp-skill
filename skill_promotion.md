# 营销API

模块: `open.promotion.*`
接口数量: 14

---

## open.promotion.coupon.create
**创建商家券**

开放平台创建营销商家券

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_promotion`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| validStartTime | Long | 否 | 1628524800000 | 使用开始时间，必须以00:00:00开始的，validityType为1的时候必传 |
| outerUniqueKey | String | 是 | 1629043199000 | outer_unique_key 调用方唯一key ，字符长度<=60 ，outer_source_type 和 outer_unique_key 结合进行幂等处理 |
| itemIds | List<Long> | 否 | [113250027985] | couponTargetType为0是必传 |
| fixedValidityTime | Long | 否 | 3600000 | 固定有效期数值，validityType为2的时候必传 |
| receiveChannel | String | 否 | "1,2" | 领取渠道。多个渠道用逗号隔开。 1-商详，74-客服发券，40-全部推广渠道，76-活动渠道 |
| reduceAmount | Long | 是 | 200 | 优惠券金额 |
| receiveStartTime | Long | 是 | 1628524800000 | 领取开始时间，必须以00:00:00开始的 |
| threshold | Long | 是 | 500 | 优惠券门槛 |
| couponTargetType | Integer | 是 | 0 | 0-商品 1-店铺 2-类目 3-全平台通用 |
| extInfo | String | 否 | {"focusSecondTime":1212} | 扩展信息。如果是新粉券，{"focusSecondTime":1212}，value是秒 |
| validityType | Integer | 是 | 1 | 优惠券使用有效期类型 1-时间段(start-end) 2-固定时间fixedTime |
| validEndTime | Long | 否 | 1629043199000 | 使用结束时间，必须以23:59:59结尾，validityType为1的时候必传 |
| receiveEndTime | Long | 是 | 1629043199000 | 领取结束时间，必须以23:59:59结尾 |
| name | String | 是 | 优惠券 | 优惠券名称 |
| totalStock | Long | 是 | 20 | 总库存 |
| receivePerLimit | Integer | 是 | 2 | 每人限领 |
| couponFrontType | Integer | 否 | 10 | 券类型。10-新粉券，11-粉丝券 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | CreateCouponResponseParam | 否 | {"couponId": 2034022985} | 券id |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1 | 调用成功 |
| 21 | 参数异常 |

---

## open.promotion.coupon.delete
**删除优惠券**

只有结束优惠券才能删除优惠券

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_promotion`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| couponId | Long | 是 | 2033102985 | 券id |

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

## open.promotion.coupon.over
**结束优惠券**

结束优惠券

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_promotion`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| couponId | Long | 否 | 2033102985 | 券配置id |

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

## open.promotion.coupon.page.list
**优惠券列表**

b端优惠券列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_promotion`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| couponTargetType | Integer | 是 | 1 | 0-商品券，1-店铺券，15-主播红包 |
| pageNo | Integer | 是 | 1 | 页号，从1开始 |
| sellerCouponStatus | Integer | 是 | 1 | 0-全部。1-未开始，2-可领取，3-已结束 |
| pageSize | Integer | 是 | 1 | 页大小 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| data | PageQueryOpenCouponData | 否 | {} | 券信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |

---

## open.promotion.coupon.query
**优惠券查询**

优惠券查询

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_promotion`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| couponId | List<Long> | 是 | [2033102985] | 优惠券id集合 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | List<MarketingOpenSellerCoupon> | 否 | [{}] | 券信息 |

---

## open.promotion.coupon.send
**优惠券发放**

给特定用户定向发放已创建好的优惠券，发放渠道为创建优惠券时可支持的渠道

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_promotion`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| couponConfigId | Long | 是 | 131233 | 券配置id |
| outerId | String | 是 | 12fa334fafafa | 外部幂等id |
| receiveChannel | Integer | 是 | 1 | 领取渠道 |
| userOpenId | String | 是 | fafaff | c端用户id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | CouponOpenSendResult | 否 | {} | 领取结果 |

---

## open.promotion.coupon.statistic
**查询优惠券使用详情**

根据优惠券id查询优惠券的使用和消耗统计信息

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_promotion`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| couponId | Long | 是 | 11 | 券id |
| businessLine | Integer | 是 | 1 | 业务线，1-快手小店 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | StatisticItem | 否 |  {} | 统计数据 |

---

## open.promotion.coupon.stock.add
**修改券库存**

修改商家券库存

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_promotion`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| couponId | Long | 否 | 2034022985 | 券配置id |
| incrementNum | Long | 否 | 5 | 增加、减少数量 |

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

## open.promotion.crowd.create
**新建人群包**

新建人群包

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_servicemarket,merchant_user`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| crowdDesc | String | 是 | 人群包描述 | 人群包描述 |
| extJson | String | 否 | "" | 附加参数 |
| crowdName | String | 是 | 近30天购买 | 人群包名称 |
| tagCondition | List<TagCondition> | 是 |  [     {       "tag_name": "item_detail_page_pv",       "condition_operator": "L_BETWEEN",       "value": [         1,         1000       ],       "start_time": "20221101",       "end_time": "20221117"     }   ] | 标签信息 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | Long | 否 | 43521213 | 人群包ID |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 11 | 创建人群包失败 |

---

## open.promotion.crowd.detail
**获取人群包详情**

获取人群包详情

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_servicemarket,merchant_user`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| crowdId | Long | 是 | 1213123 | 人群包ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | OpenCrowdDTO | 否 | {   "data": {     "id": "25005242",     "name": "KESS_RPC_测试人群包NAME-RENAME3",     "desc": "KESS_RPC_测试人群包DESC-RENAME3",     "type": 2,     "user_num": "4",     "update_time": "1668759018544",     "update_status": 2,     "expire": false   } } | 人群包详情 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 4290601 | 商家人群包不匹配 |

---

## open.promotion.crowd.edit
**编辑人群包**

编辑人群包

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_servicemarket,merchant_user`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| crowdDesc | String | 是 | "" | 人群包描述 |
| extJson | String | 否 | "" | 附加参数 |
| crowdName | String | 是 | 人群包名称 | 人群包名称 |
| tagCondition | List<TagCondition> | 是 | [     {       "tag_name": "profile_page_pv",       "condition_operator": "BETWEEN_R",       "value": [         1,         1000       ],       "start_time": "20221101",       "end_time": "20221117"     }   ] | 标签信息 |
| crowdId | Long | 是 | 31231233 | 人群包ID |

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

## open.promotion.crowd.predict
**预估人群包圈选数量**

预估人群包圈选数量

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_servicemarket,merchant_user`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| extJson | String | 否 | "" | 附加参数 |
| tagCondition | List<TagCondition> | 是 | [     {       "tag_name": "profile_page_pv",       "condition_operator": "BETWEEN_R",       "value": [         1,         1000       ],       "start_time": "20221101",       "end_time": "20221117"     }   ] | 标签信息 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | Long | 否 | 122 | 圈选人数 |

---

## open.promotion.seller.statistic
**查看商家的优惠券数据**

获取商家的x天内统计数据

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_promotion`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| startTime | Long | 是 | 1 | 开始时间，毫秒，传入的时间范围需小于1天，或者时间范围为7天、1个月 |
| endTime | Long | 是 | 1 | 结束时间，毫秒，传入的时间范围需小于1天，或者时间范围为7天、1个月 |
| businessLine | Integer | 是 | 1 | 业务线，传1 |
| couponTarget | Integer | 是 | 1 | 0-商品，1-店铺，9-全部 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | StatisticData | 否 | {} | 统计信息 |

---

## open.promotion.shop.newbie.create
**创建店铺新人券**

创建店铺新人券

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_promotion`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| couponTargetType | Integer | 是 | 1 | 券的作用对象类型，0-商品，1-店铺 |
| itemId | List<Long> | 否 | [] | couponTargetType是0时，指定的商品id |
| couponPrice | Long | 是 | 1 | 券面额，分 |
| couponEnd | Long | 是 | 1 | 券结束时间，毫秒，要依23:59:59结尾的时间换成毫秒数 |
| couponFrontType | Integer | 否 | 1 | 券类型，店铺新人传1 |
| couponBase | Long | 是 | 1 | 券门槛，分 |
| status | Integer | 否 | 1 | 券状态，传 0 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_mag | String | 否 | Success | ok |
| data | CreateShopNewbieCouponResponseParam | 否 | {"couponConfigId":21313} | 券id |

---
