# 订单API

模块: `open.order.*`
接口数量: 21

---

## open.order.address.audit.approve
**商家同意买家修改地址申请**

1.订单已支付后&发货前买家可申请修改收货地址，买家6小时内申请由平台自动审核，买家6小时后申请由商家审核。不支持定金预售订单
2.操作此API前，需要先从订单详情API中获取地址审核状态，[已审核的订单请勿重复操作@red]
3.仅允许[主品订单id@red]操作
4.订单收货地址变更场景见[《订单解决方案》@https://open.kwaixiaodian.com/solution/detail?pageSign=be565dfc5ca82ebb4683bc208f7929051642600363280#section-10]

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| oid | Long | 是 | 202110987654321 | 订单id，仅允许主品订单id，即orderBaseInfo.oid字段 |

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
| 2001 | 买家修改地址申请已经完成审核，不需要重复审核 |
| 5001 | 抱歉，系统异常，请稍后重试 |

---

## open.order.address.audit.reject
**商家拒绝买家修改地址申请**

1.订单已支付后&发货前买家可申请修改收货地址，买家6小时内申请由平台自动审核，买家6小时后申请由商家审核。不支持定金预售订单
2.操作此API前，需要先从订单详情API中获取地址审核状态，[已审核的订单请勿重复操作@red]
3.订单收货地址变更场景见[《订单解决方案》@https://open.kwaixiaodian.com/solution/detail?pageSign=be565dfc5ca82ebb4683bc208f7929051642600363280#section-10]

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| oid | Long | 是 | 202110987654321 | 订单id |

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
| 2001 | 买家修改地址申请已经完成审核，不需要重复审核 |

---

## open.order.address.update
**商家更改订单收货地址**

1.支持商家修改待发货状态的订单收货地址，支持增量更新和全量更新；不支持其他状态的订单以及定金预售订单修改地址；
2.全量更新时所有字段都必传，增量更新时可以只传有更新的字段；
3.收货地址为级联关系，因此若收货地址的任何一级有更新，收货地址的省市区和详细地址字段都必传
4.若商家变更了收货地址，必须通过此API回传新地址给平台，否则将被发货拦截，订单收货地址变更场景见[《订单解决方案》@https://open.kwaixiaodian.com/solution/detail?pageSign=be565dfc5ca82ebb4683bc208f7929051642600363280#section-10]

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| consignee | String | 否 | 张三 | 收货人名称，全量更新必传，增量更新时若不更改收货人人姓名可不传 |
| mobile | String | 否 | 13333333333 | 收货人手机号，全量更新必传，增量更新时若不更改收货人手机号可不传 |
| provinceCode | Long | 否 | 11 | 省份code，增量更新时若地址有更新必传，查询[快手行政区划库API@https://open.kwaixiaodian.com/docs/api?apiName=open.address.district.list&version=1]获取code |
| province | String | 否 | 浙江省 | 收货省份，增量更新时若地址有更新必传 |
| cityCode | Long | 否 | 1101 | 收货城市code，增量更新时若地址有更新必传，查询[快手行政区划库API@https://open.kwaixiaodian.com/docs/api?apiName=open.address.district.list&version=1]获取code |
| city | String | 否 | 杭州市 | 收货城市，增量更新时若地址有更新必传 |
| districtCode | Long | 否 | 110101 | 收货区code，增量更新时若地址有更新必传，查询[快手行政区划库API@https://open.kwaixiaodian.com/docs/api?apiName=open.address.district.list&version=1]获取code |
| district | String | 否 | 西湖区 | 收货区，增量更新时若地址有更新必传 |
| address | String | 否 | 法云弄888号 | 收货详细地址，增量更新时若地址有更新必传，若收货地址任何一级有更新，则省市区和详细地址字段都必传 |
| orderId | Long | 是 | 2202100000002001 | 订单id |
| isPartialUpdate | Boolean | 否 | false | 是否部分更新，false-全量更新，true-增量更新 |
| town | String | 否 | 某个街道 | 收货街道，增量更新时若地址有更新必传 |
| townCode | Long | 否 | 11010101 | 收货街道code，增量更新时若地址有更新必传，查询[快手行政区划库API@https://open.kwaixiaodian.com/docs/api?apiName=open.address.district.list&version=1]获取code |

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
| 2 | 修改订单地址失败 |
| 2001 | 手机号填写错误 |

---

## open.order.buyer.order.list
**筛选买家在店铺的订单列表**

通过买家openId获取其在当前店铺的所有订单信息

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| buyerOpenId | String | 是 | 5b748d88e7d24413c0656638e87d8322 | 加密后的买家id |
| cursor | String | 是 | "0" | 游标 |
| limit | Integer | 是 | 10 | 请求条数 |
| orderStatus | List<Integer> | 否 | [0,10,30,40,50,70,80] | 订单状态，不填代表全部 |
| orderSourceType | List<Integer> | 否 | [98,99,101] | 订单来源，自建订单包括（98,99,101），不传代表查询全部 |
| startTime | Long | 否 | 1654655723292 | 订单创建的开始时间 |
| endTime | Long | 否 | 1654655723292 | 订单创建的结束时间 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | BuyerOrderListData | 否 | {} | 订单列表 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 2001 | 入参非法，参数不合法 |

---

## open.order.cursor.list
**获取订单列表**

1.获取商家视角的订单列表信息
2.只允许获取90天内的订单数据
3.若调用超时，请减少筛选条件，并将orderViewStatus值设置为1后重试

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| orderViewStatus | Integer | 是 | 1 | 订单状态，0未知 1 全部 2 待付款 3 待发货 4 待收货（已发货）5 已收货 6 交易成功订单 7 已关闭订单。若此API返回超时，请传入1后重试 |
| pageSize | Integer | 是 | 10 | 每页请求数量  最多一页50条 |
| sort | Integer | 否 | 1 | 1时间降序 2时间升序  默认降序 |
| queryType | Integer | 否 | 1 | 1按创建时间查找  2按更新时间查找 ；默认创建时间，值为1时只允许获取创建时间90天内的订单数据，值为2时仅允许获取更新时间90天内且创建时间240天内的订单数据 |
| beginTime | Long | 是 | 1543817629000 | 订单生成时间的开始时间，单位毫秒， 不能小于90天前，且需要小于结束时间 |
| endTime | Long | 是 | 1543817629000 | 订单生成时间的截止时间，单位毫秒，与开始时间的时间范围不大于7天 |
| cpsType | Integer | 否 | 1 | 分销类型 0-全部 1-普通订单 2-分销订单 |
| cursor | String | 是 | 157356441188_2021345676543 | 游标内容  第一次传空串，之后传上一次的cursor返回值，若返回“nomore”则标识到底 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | OrderListData | 否 | {} | 订单列表 |

---

## open.order.decrypt.batch
**批量解密订单**

1.仅用于解密实物发货订单的密文数据为明文
2.解密额度在商家维度，商家在小店PC端、APP端和API上共享解密额度
3.商家侧详细解密规则查看[【官方公告】快手升级消费者隐私信息加密公告@https://edu.kwaixiaodian.com/bbs/web/article?id=16556&layoutType=4]
4.ISV侧解密常见问题查看[FAQ -开放平台-数据安全@https://open.kwaixiaodian.com/faq/list?cateId=41406]

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| batchDecryptList | List<DecryptBaseMetaInfo> | 是 | [] | 批量解密list，每次请求，报文条数不超过100条。 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| batchDecryptResultList | List<DecryptResultMetaInfo> | 否 | [] | 解密信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1001 | 参数不合法 |
| 700003 | 解密失败 |
| 700006 | 报文长度过长 |
| 70011 | 商家解密额度超过限制，不允许解密 |
| 70012 | 订单已关闭或订单已完成，不允许解密 |
| 70013 | 订单风控校验不通过，不允许解密 |
| 70014 | 订单状态未知或查询不到订单 |
| 70015 | 当前商家无权解密请求的订单信息，请检查订单是否属于当前商家 |
| 1002 | 数据不存在 |
| 1034 | 请求方式不合法 |

---

## open.order.deliver.merge.check
**订单合并发货检查**

用于判断一批订单是否可以使用同一收件人信息合并发货：
1. 批处理上限为 100 条订单
2. 优先通过 open_address_id 判断：一致的订单可直接合单。若不一致，则可通过 open_buyer_id 或 open_buyer_id + 脱敏信息判断是否可能合单，如存在可能性，再调用合单校验接口进行确认。
3. 本接口仅判断订单收货地址是否一致，不会执行实际合并操作

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| mergeList | List<OpenOrderMergeDeliveryInfo> | 是 | [{"oid":123}] | 合并发货信息列表 |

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
| enableMergeList | List<EnableMergeDeliveryData> | 否 | [{"oid":123}] | 合并发货校验结果 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 参数异常 |

---

## open.order.desensitise.batch
**批量脱敏订单**

根据订单密文信息返回订单脱敏信息，用于脱敏信息展示

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| batchDesensitiseList | List<DesensitiseBaseMetaInfo> | 是 | [] | 批量脱敏list，每次请求，报文条数不超过100条。 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| batchDesensitiseResultList | List<DesensitiseResultMetaInfo> | 否 | [] | 脱敏结果 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1001 | 参数不合法 |
| 700002 | 脱敏失败 |
| 700006 | 报文长度过长 |

---

## open.order.detail
**获取订单详情**

1.获取商家视角的订单详情
2.主品订单信息和附属的赠品订单信息一起返回
3.主品订单及其赠品订单有单独的订单id和订单状态，一单一品多数量，只要发货至少一个品，即使未全部发货，状态也会流转到”已发货40“
4.需要根据主品订单和赠品订单各自的DeliveryInfo.deliveryNum（已发货商品数）和ItemInfo.num（订单商品数）的数量情况来判断主品/赠品订单是否全部发货

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| oid | Long | 是 | 202110987654321 | 订单id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | OrderDetail | 否 | {} | 订单详情 |

---

## open.order.encrypt.batch
**批量加密订单**

批量加密订单明文信息为密文

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| batchEncryptList | List<EncryptBaseMetaInfo> | 是 | [] | 明文list，每次请求，报文条数不超过100条。 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| batchEncryptResultList | List<EncryptResultMetaInfo> | 否 | [] | 加密结果 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 成功 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1001 | 参数不合法 |
| 700004 | 加密失败 |
| 700006 | 报文长度过长 |

---

## open.order.goods.split.deliver
**订单拆单发货**

1.支持主品订单、支持赠品订单、支持整单发、支持拆单发，可以完全兼容发货API逻辑
2.订单为"待发货"状态&&无正在执行的退款&&订单API出参disableDeliveryReasonCode和riskCode没有值时，允许操作订单拆单发货API
3.主品/赠品订单有各自的订单状态，只要发了订单id下的至少1个商品，订单id下的状态就会推进到”已发货“，赠品订单只可以使用拆单发货接口发货

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| mainOrderId | Long | 是 | 2954405421111 | 主订单id值 |
| deliveryItemInfoList | List<SplitDeliveryGoodsPackageItemDTO> | 是 | [] | 发货信息 |
| deliveryStatus | List<SplitDeliveryGoodsStatusRequest> | 否 | [] | 发货状态 |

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
| 10 | 当前发货高峰期，触发了发货接口频控限流 |
| 21 | 业务参数校验异常 |
| 62294117 | 请输入拆单发货包裹信息 |
| 62294116 | 发送快递数量到达上限，请分批次操作 |
| 62294118 | 请输入正确的快递包裹信息 |
| 62294119 | 请输入正确的货品信息 |
| 62294120 | 赠品订单发货时须传入主品订单号，发货失败 |
| 3608 | 订单鉴权失败 |
| 3615 | 订单状态不支持发货（重复发货）或者快递公司编号不对 |
| 62294303 | 该订单暂不允许拆单发货 |
| 62294304 | 有退款中订单，不能发货 |
| 62294305 | 当前发货件数超过订单商品数，无法发货 |
| 62294307 | 订单仅待发货、部分发货状态可继续发货 |

---

## open.order.search.index.batch
**批量获取密文索引串**

根据明文信息批量获取密文索引串，可根据密文索引串进行比对合单

- 请求方式: `POST`
- 版本: 1
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| indexParamList | List<IndexParamData> | 是 | [] | 批量检索参数列表，每次请求，报文条数不超过100条 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| indexResultList | List<IndexResultData> | 否 | [] | 检索结果 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 700005 | 获取检索信息失败 |
| 700006 | 报文长度过长 |

---

## open.order.tag.flag
**获取订单列表旗帜（待下线）**

将在10.11号废弃下线，请使用[订单列表API@https://open.kwaixiaodian.com/zone/docs/api?name=open.order.cursor.list&version=1]直接获取旗帜信息

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| orderViewStatus | Integer | 是 | 1 | 订单状态，0未知 1 全部 2 待付款 3 待发货 4 待收货（已发货）5 已收货 6 交易成功订单 7 已关闭订单 |
| pageSize | Integer | 是 | 10 | 每页请求数量  最多一页50条 |
| sort | Integer | 否 | 1 | 1时间降序 2时间升序  默认降序 |
| queryType | Integer | 否 | 1 | 1按创建时间查找  2按更新时间查找  默认创建时间 |
| beginTime | Long | 是 | 1543817629000 | 订单生成时间的开始时间，单位毫秒， 不能小于90天前，且需要小于结束时间 |
| endTime | Long | 是 | 1543817629000 | 订单生成时间的截止时间，单位毫秒，与开始时间的时间范围不大于7天 |
| cpsType | Integer | 否 | 1 | 分销类型 0-全部 1-普通订单 2-分销订单 |
| cursor | String | 是 | 157356441188_2021345676543 | 游标内容  第一次传空串，之后传上一次的cursor返回值，若返回“nomore”则标识到底 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | OrderListFlagData | 否 | {} | 旗帜信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 2001 | 开始时间beginTime不能小于 90 天 |
| 5001 | 查询订单失败 |

---

## open.order.takerate.inquiry
**订单费率查询**

结算侧为开放平台提供计费试算查询服务，帮助商户通过开放平台可以在订单未发生前试查大概的TR收费情况。该试算接口查到的数据唯一等于下单时刻的TR费率，真实收取值还是按订单实际收取为准。

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| orderTime | Long | 是 | 1641975984788 | 时间戳格式 |
| params | Map | 是 | {     "categoryId": "1015",     "merchantShopType": "1"   } | categoryId、merchantShopType 分别为，商品类目id、店铺类型 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| trRuleValueType | String | 否 | 1 | TakeRate费率类型 |
| ruleValue | String | 否 | 50 | 费率 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |

---

## open.seller.order.close
**关闭订单**

关闭订单，待付款订单可关闭

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| orderId | Number | 是 | 123 | 订单编号 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 错误码描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 2 | 订单状态已变更,不能关闭订单 |

---

## open.seller.order.fee.detail
**获取订单费用详情**

获取订单费用详情

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| orderId | Long | 是 | 123 | 订单id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| data | MerchantOrderFeeInfoView | 否 | {} | 金额信息 |
| error_msg | String | 否 | SUCCESS | 错误码描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 11 | 服务异常 |
| 2002 | 订单不存在 |

---

## open.seller.order.goods.deliver
**订单发货**

1.只支持整单发货，只支持发主品订单
2.赠品订单发货需使用[拆单发货API@https://open.kwaixiaodian.com/zone/docs/api?name=open.order.goods.split.deliver&version=1]
3.订单为"待发货"状态&&无正在执行的退款&&订单API出参disableDeliveryReasonCode和riskCode没有值时，允许操作订单发货API
4. 2024年11月25日后，对于使用相同快递单号重复调用该发货接口，会幂等返回发货成功
5.无需物流类型订单暂不支持

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| returnAddressId | Long | 否 | 295440542222 | 商家退货地址，可从查询商家地址列表API-open.address.seller.list中获取退货地址 |
| qualityParam | String | 否 | {"reportUrl":"reportUrlValue","qualityInspectionNo":"qualityInspectionNoValue","sn":"snValue"} | 质检信息专用非必填，发货可忽略 |
| expressNo | String | 是 | SF1233 | 快递单号 |
| expressCode | Integer | 是 | 123 | 快递公司code，由[快递公司编码@https://open.kwaixiaodian.com/docs/dev?pageSign=3d4aa40abaab83c4a5f5839f6848dcb71614264033704]获取 |
| orderId | Number | 是 | 123 | 订单编号 |
| serialNumberList | List<String> | 否 | ["1111", "222"] | SN码列表，30位以内字符，当订单API出参orderDeliveryInfo.serialNumberInfo.serialType（商品码类型）值包含[1]时，发货必传SN码 |
| imeiList | List<String> | 否 | ["1111", "222"] | IMEI码列表，15-17位数字，当订单API出参orderDeliveryInfo.serialNumberInfo.serialType（商品码类型）值包含[2]时，发货必传IMEI码 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 错误码描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 8 | 当前发货高峰期，触发了发货接口频控限流 |
| 11 | 不符合平台发货规则被拦截 |
| 21 | 此订单正在执行退款或正在被审核，不能发货 |
| 3608 | 订单鉴权失败 |
| 3615 | 订单状态不支持发货（重复发货）或者快递公司编号不对 |
| 4001 | 用户退货地址不存在 |
| 200012 | 订单状态不支持发货 |

---

## open.seller.order.goods.logistics.append
**追加包裹**

订单追加发货包裹，入参oid只支持主品订单id
1.普通订单状态为”已发货“后，可以使用追加包裹
2.主品赠品订单为”已发货“，并且所有主品赠品商品都”全部发货“后，可以使用追加包裹

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| expressCode | Integer | 是 | 123 | 物流公司编码 |
| oid | Long | 是 | 123 | 订单id，只允许传主品订单id |
| expressNo | String | 是 | SF1233 | 快递单号 |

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
| 102 | 当前订单状态已变更，无法追加包裹 |
| 103 | 包裹已达到最大数量，无法继续追加 |
| 104 | 同一订单，运单号不允许重复 |
| 11 | 运单号和物流公司不匹配 |
| 111 | 不支持该订单类型补发 |
| 21 | 订单处于待买家选择车型状态，无法发货 |
| 3608 | 订单鉴权失败 |
| 3615 | 订单处理失败 |
| 8 | 网络繁忙，请稍后再试 |

---

## open.seller.order.logistics.update
**更新订单物流信息**

根据订单id和包裹id更新订单的物流信息，支持主赠订单

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| expressCode | Integer | 是 | 1 | 快递公司code |
| expressNo | String | 是 | SF123 | 快递单号 |
| logisticsId | Long | 否 | 123 | 包裹id，支持传入订单详情API出参orderLogisticsInfo. logisticsId（主品订单包裹id）或subOrderInfo. subOrderLogisticsInfo.logisticsId（赠品订单包裹id） |
| orderId | Number | 是 | 123 | 订单id，只允许传入主品订单id，即获取订单详情API出参orderBaseInfo.oid(订单id) |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 错误码描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 11 | 运单揽收时间早于支付时间 |
| 21 | 真宝仓订单不支持自主修改运单号 |
| 3608 | 订单鉴权失败 |

---

## open.seller.order.note.add
**添加订单插旗备注**

添加订单插旗和备注信息，插旗颜色无法清除，默认GREY，备注为追加逻辑，可添加空备注

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| orderId | Number | 是 | 123 | 订单编号 |
| staffId | Number | 否 | 123 | 员工ID |
| note | String | 否 | 备注 | 备注  字符数<=200 |
| flag | Integer | 否 | 3 | 0：表示不插旗; 1：RED; 2：YELLOW; 3：GREEN; 4：BLUE; 5：PURPLE; 6：GREY; |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1正确，其他返回码表示接口未执行成功 |
| error_msg | String | 否 | SUCCESS | 错误码描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 9 | 订单结转中 |
| 21 | 订单号为空 |
| 5001 | 服务错误 |

---

## open.seller.order.sku.update
**修改订单规格信息**

根据订单id和商品id修改订单的商品规格信息，需要买家同意后，商家可进行修改

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_order`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| orderId | Long | 是 | 123 | 订单id |
| itemId | Long | 是 | 123 | 商品id |
| oldSkuId | Long | 是 | 123 | 订单商品老skuID |
| newSkuId | Long | 是 | 123 | 订单商品新skuID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 错误码描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 2 | 请选择与最新规格不同的规格值 |
| 2001 | 无法识别的规格 |

---
