# 物流API

模块: `open.address.*`
接口数量: 14

---

## open.address.district.list
**查询快手行政区划库**

快手目前使用的[国家统计局的2021版本@http://www.stats.gov.cn/tjsj/tjbz/tjyqhdmhcxhfdm/2021/index.html] 直辖市名称一二级相同，如一级北京市，二级北京市。嘉峪关市 儋州市 中山市 东莞市下面的  三级和四级 名称一样， code也一样
快手行政区划库旧版使用的是[国家统计局2017版本@http://www.stats.gov.cn/tjsj/tjbz/tjyqhdmhcxhfdm/2017/index.html]，在此基础上添加了广东省深圳市光明区（440311）和四川省宜宾市叙州区（511504）。
2017版为三级地址，[2021版为四级地址@red]，正向交易订单的收货地址已全量升级为四级地址，入参请使用2021版本

- 请求方式: `GET`
- 版本: 1
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| districtVersion | String | 是 | 2021 | 行政区划：2017, 2021。四级地址请传入2021版本 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| data | DistrictData | 否 | {} | 区划列表 |
| result | Integer | 否 | 1 | 错误码 |
| error_msg | String | 否 | success | 错误信息 |

---

## open.address.seller.create
**新增商家地址**

1.商家的发货地址和退货地址创建时若设为默认地址，则其它同类型地址都被设为非默认
2.商家的发货地址和退货地址最多可以各创建50个
3.若商家的发货地址或退货地址需要超过50个，请在支持中心-提交工单
4. 目前地址录入行政区划，已开启校验，行政区划 只接收[快手行政区地址API@https://open.kwaixiaodian.com/docs/api?apiName=open.address.district.list] 2021版本四级地址信息

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_logistics`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| baseInfo | BaseAddressInfo | 是 | {} | 地址信息 |
| defaultAddress | Boolean | 是 | false | 是否默认 |
| addressType | Integer | 是 | 2 | 地址类型：2-退货地址；3-发货地址 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| data | AddressIdInfo | 否 | {} | data |
| result | Integer | 否 | 1 | 错误码 |
| error_msg | String | 否 | success | 错误信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 当前详细地址并非在省市对应的范围内，商家无法发货 |

---

## open.address.seller.delete
**删除商家地址**

删除商家地址，不允许删除默认地址

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_logistics`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| addressId | Long | 是 | 123 | 地址id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 错误码 |
| error_msg | String | 否 | success | 错误信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 默认地址不可删除 |

---

## open.address.seller.get
**获取商家地址详情**

通过地址ID获取商家地址详情

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_logistics`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| addressId | Long | 是 | 123 | 地址id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| data | FullAddressInfo | 否 | {} | data |
| result | Integer | 否 | 1 | 错误码 |
| error_msg | String | 否 | success | 错误信息 |

---

## open.address.seller.list
**查询商家地址列表**

查询商家地址列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_logistics`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| addressType | Integer | 是 | 2 | 地址类型：2-退货地址；3-发货地址 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| data | List<FullAddressInfo> | 否 | data | data |
| result | Integer | 否 | 1 | 错误码 |
| error_msg | String | 否 | success | 错误信息 |

---

## open.address.seller.update
**更新商家地址**

根据地址id更新商家地址管理里的地址信息，若更新时设为默认地址，则将其它地址都设为非默认；更新时不允许将默认地址设为非默认地址。

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_logistics`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| baseInfo | BaseAddressInfo | 是 | {} | baseInfo |
| defaultAddress | Boolean | 是 | false | 是否默认 |
| addressId | Long | 是 | 1234 | 地址id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 错误码 |
| error_msg | String | 否 | SUCCESS | 错误信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 默认地址不可取消默认 |

---

## open.logistics.express.template.add
**新增运费模板**

新增运费模板，非偏远地区必须包邮，偏远地区建议包邮，使用详见《[【运费模板】使用教程@https://university.kwaixiaodian.com/kwaishop/newKnowledge/588820420804636766/581287827683016715]》

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_logistics`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| sendProvinceName | String | 是 | 浙江省 | 省份名称 |
| sendDistrictCode | Long | 是 | 110001 | 区域编码（6位） |
| sendTime | Integer | 是 | 0 | 【已废弃】承诺发货时间，传0即可 |
| sendCityName | String | 是 | 杭州市 | 城市名称 |
| calType | Integer | 是 | 1 | 计费类型：1-按件计费；2-按重量计费 |
| name | String | 是 | 江浙沪包邮运费模板 | 运费模板名称 |
| sourceType | Integer | 是 | 10 | 来源：10-Android；  20-iOS；  30-PCWEB；  40-SYSTEM |
| sendProvinceCode | Long | 是 | 31 | 省份编码（2位） |
| sendCityCode | Long | 是 | 1100 | 城市编码（4位） |
| config | String | 是 | {"type":1,"content":{"includeProvinces":[12,14,15,21,22,23,31,32,33,34,35,36,37,41,42,43,44,45,46,50,51,52,53,61,62,63,64],"excludeProvinces":[{"code":null,"codeList":[65,540522],"reasonCode":2}],"provinceFees":[{"type":1,"code":null,"codeList":[13,110113],"baseCount":1,"baseFee":900,"perAddCount":1,"perAddFee":100,"includeCount":10,"includeUnit":"count"}]}} | type：目前只有1一种；includeProvinces：包邮省（只能为省code）；excludeProvinces：不配送地区，历史数据有code（只能为省code），已迁移到codeList（支持省市区多级code），若有codeList字段，将以codeList计算运费； reasonCode：不配送原因（1-台风，2-距离，3-重量，4-国家会议，5-合作快递不配送该区域，6-合作快递该区域服务差，7-其他）； provinceFees：运费规则，历史数据有code（只能为省code），已迁移到codeList（支持省市区多级code），若有codeList字段，将以codeList计算运费； baseCount：起步件数； baseFee：起步运费（分） ；perAddCount：递增件数； perAddFee：递增运费金额（分）； includeCount：满N件包邮 ；includeFee：满N包邮（分）； includeUnit：count代表件，price代表钱 |
| sendDistrictName | String | 是 | 西湖区 | 区域名称 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1：成功 |
| error_msg | String | 否 | success | 返回码描述 |
| data | CreateExpressTemplateVO | 否 | {} | 创建结果 |

---

## open.logistics.express.template.detail
**查询运费模板详情**

根据运费模板id查询运费模板，结合快手行政区划库接口open.address.district.list进行查询

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_logistics`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| id | Long | 是 | 1167592 | 运费模板id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1：成功 |
| error_msg | String | 否 | success | 返回码描述 |
| data | ExpressTemplateDetailVO | 否 | {} | 返回数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 无权限 |
| 3710 | 运费模板不存在 |

---

## open.logistics.express.template.list
**批量查询运费模板**

根据偏移量、查询结果数、是否被使用 批量查询运费模板

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_logistics`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| offset | Long | 是 | 1 | 偏移量。按照模板的创建时间倒序排列，最新创建的模板offset=0，次新的offset=1，以此类推 |
| limit | Long | 是 | 5 | 返回的结果中的运费模板的个数 |
| searchUsed | Boolean | 是 | true | false表示不查询运费模板的是否使用状态。所以当该值为false时，接口返回结果中的所有模板的used字段恒定为false |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1：成功 |
| error_msg | String | 否 | success | 返回码描述 |
| data | ExpressTemplateListVO | 否 | {} | 返回数据 |

---

## open.logistics.express.template.sale.limit
**查询商家所有运费模板限售信息**

查询商家所有运费模板限售信息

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
| data | TemplateSaleLimitInfo | 否 | {} | 响应数据 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| code | String | 否 | S-2197110-3333 | 错误码 |

---

## open.logistics.express.template.sale.limit.remove
**一键解除全部模板限售**

一键解除全部模板限售

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_logistics`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| feeShipConfig | String | 是 |   [ {     "codeList": [11],     "baseCount":3,     "baseFee":2,     "perAddCount":1,     "perAddFee":10,     "includeCount":1,     "includeUnit":"count",      "type":1,        "freeShipping": 1    }]  |    // ${baseCount}件内 ${baseFee} 元，每增加${perAddCount}件，加${perAddFee}元    // 指定条件包邮：满 ${includeCount}   ${includeUnit}  包邮 |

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

---

## open.logistics.express.template.update
**更新运费模板**

更新运费模板，非偏远地区必须包邮，偏远地区建议包邮，使用详见《[【运费模板】使用教程@https://university.kwaixiaodian.com/kwaishop/newKnowledge/588820420804636766/581287827683016715]》

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_logistics`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| sendDistrictCode | Long | 是 | 110001 | 区域编码（6位） |
| sendCityName | String | 是 | 杭州市 | 城市名称 |
| calType | Integer | 是 | 1 | 计费类型：1-按件计费；2-按重量计费 |
| sourceType | Integer | 是 | 10 | 传0即可；10-Android；  20-iOS；  30-PCWEB；  40-SYSTEM |
| sendProvinceCode | Long | 是 | 31 | 省份编码（2位） |
| sendCityCode | Long | 是 | 1100 | 城市编码（4位） |
| sendDistrictName | String | 是 | 西湖区 | 区域名称 |
| sendProvinceName | String | 是 | 浙江省 | 省份名称 |
| sendTime | Integer | 是 | 0 | 【已废弃】承诺发货时间，传0即可 |
| name | String | 是 | 江浙沪包邮运费模板 | 运费模板名称 |
| id | Long | 是 | 12 | 运费模板id |
| config | String | 是 | {"type":1,"content":{"includeProvinces":[11,12],"excludeProvinces":[{"code":62,"codeList":null,"reasonCode":7}],"provinceFees":[{"code":61,"codeList":[31],"baseCount":1,"baseFee":2,"perAddCount":3,"perAddFee":10,"includeCount":1,"includeUnit":"块","type":1}]}} | type：目前只有1一种；includeProvinces：包邮省（只能为省code）；excludeProvinces：不配送地区，历史数据有code（只能为省code），已迁移到codeList（支持省市区多级code），若有codeList字段，将以codeList计算运费； reasonCode：不配送原因（1-台风，2-距离，3-重量，4-国家会议，5-合作快递不配送该区域，6-合作快递该区域服务差，7-其他）； provinceFees：运费规则，历史数据有code（只能为省code），已迁移到codeList（支持省市区多级code），若有codeList字段，将以codeList计算运费； baseCount：起步件数； baseFee：起步运费（分） ；perAddCount：递增件数； perAddFee：递增运费金额（分）； includeCount：满N件包邮 ；includeFee：满N包邮（分）； includeUnit：count代表件，price代表钱 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1：成功 |
| error_msg | String | 否 | success | 返回码描述 |

---

## open.logistics.recommend.express.query
**订单快递推荐**

用于打单发货场景的订单快递推荐查询

- 请求方式: `POST`
- 版本: 1
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| sendAddress | SendAddressDTO | 否 | {} | 地址信息 |
| companyKey | List<Integer> | 否 | [] | 可用快递范围（非必填，尽量不要填） |
| orderId | List<Long> | 是 | [] | 订单id数组 |
| sellerId | Long | 是 | 12345 | 商家ID |
| includeNotSubscribeCompany | Boolean | 否 | false | 是否需要推荐电子面单未合作快递 |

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
| data | List<OrderRecommendResult> | 否 | [] | 数据体 |

---

## open.logistics.trouble.net.site.page.query
**差网点分页查询**

分页查询差网点管控信息

- 请求方式: `GET`
- 版本: 1
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| cityCode | List<Long> | 否 | [3301] | 城市code |
| expressCompanyCode | String | 是 | YTO | 物流商编码 |
| provinceCode | List<Long> | 否 | [33] | 省code |
| controlStatus | Integer | 是 | 4 | 管控状态，1:不管控，2:预警中，3:暂停签约，4:冻结中 |
| pageNo | Integer | 是 | 1 | 页码 |
| pageSize | Integer | 是 | 10 | 分页大小 |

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
| data | TroubleNetSitePageResult | 否 | {} | 差网点分页结果 |

---
