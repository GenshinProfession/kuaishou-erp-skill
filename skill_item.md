# 商品API

模块: `open.item.*`
接口数量: 57

---

## open.item.autopass.edit
**免审编辑商品**

更改商品的库存、价格和服务承诺等信息，无需审核直接生效

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 3221412313 | 商品唯一id |
| purchaseLimit | Boolean | 否 | true | 是否限购 |
| limitCount | Integer | 否 | 99 | 限购数量 |
| itemRemark | String | 否 | 商品备注 | 商品备注 |
| skuList | OpenApiAutoPassSkuDTO[] | 否 | [{}] | sku信息 |
| serviceRule | ServiceRule | 否 | {} | 服务规则 |
| expressTemplateId | Long | 否 | 12321321 | 运费模板Id |
| saleTimeFlag | Boolean | 否 | false | 是否定点开售 |
| timeOfSale | Long | 否 | 1631001896457 | 定点开售时间 |
| payWay | Integer | 否 | 2 | 支付方式：1 货到付款 2 在线支付 3 在线支付和货到付款 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | AddItemResponseParam | 否 | {} | 返回内容 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1120001 | 发送消息SecondHandQualificationService失败 |
| 1060010 | 服务出小差了，请稍后重试~ |
| 1220021 | 商品当前状态不允许进行操作 |
| 1240238 | 商品开售时间不能早于当前时间 |
| 1240040 | 划线价须知未确认 |
| 1240140 | 该商品参与平台补贴活动中,暂不支持新增SKU |
| 1240141 | 商品价格锁定, 禁止修改sku售卖价 |
| 1220011 | 商品锁定目前不支持修改 |
| 1240007 | xx字段的长度必须小于等于xx个字符(xx个汉字) |
| 1240050 | xx字段只能包含中文、英文、数字 |
| 1220034 | 由于类目调整，当前商品所属类目无法查询到，请根据最新的类目进行编辑修改 |
| 1240112 | 当前类目要求商品必须支持「服务承诺-{0}」，请设置「服务承诺-{0}」 |
| 1240205 | 提交的商品资质信息有误, 请检查后重新提交 |
| 1240010 | xx字段包含敏感词 |
| 1240213 | 您的运费模板已失效，请重新选择后提交 |
| 8070020 | 服务出小差了，请稍后重试~ |
| 8070021 | 服务出小差了，请稍后重试~ |
| 8070022 | 服务出小差了，请稍后重试~ |
| 8070023 | 服务出小差了，请稍后重试~ |
| 8070024 | 服务出小差了，请稍后重试~ |
| 8070025 | 服务出小差了，请稍后重试~ |
| 1240183 | 店铺不符合预售门槛，相关说明请点击https://ppg.m.etoote.com/doodle/wToqXcTs.html |
| 1140001 | 操作频繁，请稍后重试！ |
| 1241036 | 不支持的退货类型 |
| 1220044 | 您选择的类目需要补缴{0}保证金，请前往电脑端登录「网页版快手小店-账户资金-保证金」缴纳 |
| 1220029 | 您选择的类目在{0}暂不开放，类目开放明细可查询 https://edu.kwaixiaodian.com/rule/web/detail?id=tjYW6tntgd |
| 1220030 | （线上定邀）您选择的类目需要定向邀请开通。请前往电脑端「店铺管理-店铺信息设置-行业资质」进行开通> |
| 1240150 | 当前类目商品价格不能高于{0}元 |
| 1240156 | 根据平台规则，发货时间必须在{0}~{1}天区间内 |
| 1220046 | 您选择的商品类目仅限定签约入仓后发布。如果您想发布并售卖该类目商品，请在快手小店-物流管理-真宝仓质检页面完成线上签约操作。\n签约后请及时与真宝仓建联，并将订单送到真宝仓发货，私下发货会导致钱货两失！ |
| 1220042 | 您选择的商品类目所需资质尚未上传或已失效或未通过等，请前往电脑端「店铺管理-店铺信息-行业资质」维护资质或查询状态，详见《店铺行业资质要求》 |
| 1220032 | 您暂无该类目的经营权限，请先前往电脑端「店铺-店铺管理-资质管理-行业资质」开通。 |
| 1220012 | 您已被负向处罚，全店商品不可操作 |
| 1220013 | 您已被负向处罚，自建商品不可操作 |
| 1220015 | 您已被负向处罚，指定类目商品不可操作 |
| 1220016 | 您已被负向处罚，当前商品不可操作 |
| 1220017 | 您已被负向处罚，不可新增或编辑商品 |
| 1220018 | 您已被负向处罚，不可新增商品 |
| 1220019 | 您已被负向处罚，不可编辑商品 |
| 1240048 | 您已被负向处罚，该品牌暂不可使用 |

---

## open.item.brand.list.get
**获取品牌列表**

1.获取商品类目下的品牌列表，可以根据品牌名称进行模糊搜索，返回内容有序
2.若在类目下搜索不到品牌，请检查在该类目下是否进行了品牌申报
3.商家品牌申报入口-[品牌申报@https://s.kwaixiaodian.com/goods/brand/apply?from=edit]
4.品牌申报查询入口-[申报查询@https://s.kwaixiaodian.com/goods/brand/list]

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| cursor | Integer | 是 | 0 | cursor第一次请求传0，之后传rpc接口返回的cursor值，最大不能超过2000 |
| categoryId | Long | 是 | 1003 | 类目id |
| propId | Long | 是 | 3001 | 从获取类目属性值接口中获取“品牌”的propId |
| propValue | String | 否 | "杰克" | 用作模糊查询关键字 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1：成功 |
| error_msg | String | 否 | SUCCESS | 返回错误信息 |
| data | PropValueDtoLIst | 否 | {} | 返回信息data |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 11 | 服务端错误 |
| 13 | 商品关联类目非叶子节点 |
| 21 | 定向人不能为空 |
| 2480149 | 参数cursor超过阈值 |

---

## open.item.category
**获取商品类目列表**

1.小店商品类目的变更频率较低，无需频繁拉取
2.请关注快手小店类目更新动态，按需重新拉取更新，类目更新动态请关注[《快手小店开放类目及资质一览表》 @https://www.kwaixiaodian.com/rules?id=tjYW6tntgd]

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1：成功 |
| data | GetCategoryResponseParam[] | 否 | [] | 类目列表 |
| error_msg | String | 否 | success | 错误描述 |

---

## open.item.category.config
**获取类目相关配置信息**

1.获取类目相关配置信息，返回的类目配置信息的范围与店铺类型相关
2.店铺类型与类目开放关系详情见文档《快手小店开放类目及资质一览表》https://www.kwaixiaodian.com/rules?id=tjYW6tntgd

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| categoryId | Number | 是 | 1027 | 类目id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1：成功 |
| error_msg | String | 否 | success | 返回码描述 |
| data | GetItemCategoryConfigResponseParam | 否 | {} | 返回数据 |

---

## open.item.category.optional.get
**获取商家可选类目列表**

获取完整的类目树信息，包含一级类目、二级类目、三级类目和叶子类目的ID及名称，以及当前授权商家的每级类目开通情况

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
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
| data | QueryCategoryTreeDTO[] | 否 | [] | 类目列表信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 商家id<=0参数错误 |

---

## open.item.category.prop.standard.get
**获取标品模版信息**

1、用途：该接口主要用来查询某个类目下标品的模版信息（包括：关键属性、补充属性、标品是否支持图片的信息及填写规则），这些模版信息可以用来申报、纠错标品以及发布商品
2、接口调用：传入叶子类目ID即可获取模版信息
3、模版信息使用说明
   3.1、keyPropList中都是关键属性信息，需要关注 commonRuleGroup 字段中的 必填、是否支持自定义输入规则，以及 propAlias 属性别名，inputType 属性输入类型（关键属性只有单选这一种输入类型）
   3.2、spuPropList中都是补充属性信息，需要关注 commonRuleGroup 字段中的 必填、是否支持自定义输入规则，以及 propAlias 属性别名，inputType 属性输入类型（补充属性有单选、多选、文本框 这三种输入类型）
   3.3、standardImageRule表示标品的图片规则，商家申报纠错标品需按要求填写
4、属性值说明：该接口只会返回属性项信息不会返回属性值信息，查询属性值信息请查询（open.item.category.prop.value.search）接口

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| leafCategoryId | Long | 是 | 1 | 叶子类目ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| keyPropList | TemplateCommonPropCacheDTO | 否 | {} | 关键属性信息 |
| spuPropList | TemplateCommonPropCacheDTO | 否 | {} | 补充属性（SPU属性）信息 |
| standardImageRule | StandardImageRule | 否 | {} | 标品图片规则配置 |

---

## open.item.category.prop.value.search
**搜索类目属性值**

1.搜索类目相关的属性值信息，返回的属性值配置信息的范围与店铺类型相关
2.店铺类型与类目开放关系详情见文档[《快手小店开放类目及资质一览表》@https://www.kwaixiaodian.com/rules?id=tjYW6tntgd]

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| categoryId | Number | 是 | 1027 | 类目id |
| propId | Number | 是 | 123213 | 属性id，必填 |
| propValue | String | 否 | 海贼王 | 属性值 |
| cursor | Number | 是 | 0 | 游标，如果propId=102,则最大允许输入2000 |
| limit | Number | 是 | 10 | 分页数量，最大500 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1：成功 |
| data | SearchCategoryPropValueResponseParam | 否 | {} | 返回值data |
| error_msg | String | 否 | SUCCESS | 返回说明 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 11 | 服务端错误 |
| 21 | 定向人不能为空 |
| 400 | 请求参数非法 |
| 100002 | 商品不存在 |
| 100003 | 商品id不合法 |
| 2480149 | 品牌查询，参数cursor超过阈值2000 |

---

## open.item.category.standard.check
**获取标品发品规则**

1、用途：该接口主要用来获取标品的发品规则，判断该类目是否可以用来发布标品
2、接口使用：传入叶子类目ID即可返回对应的发品规则
3、发品规则说明 ：
  「1-标品强管控」：表示该类目是强管控的，用该类目只能发布标品
  「2-标品弱管控」：表示该类目是弱管控的，既可以用来进行标品发品，也可以进行普通商品发品
  「0-非标品管控」：表示该类目没有配置标品管控规则，不能用来发布标品

- 请求方式: `GET`
- 版本: 1
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| leafCategoryId | Long | 是 | 12345 | 1 |
| brandId | Long | 否 | 1 | 品牌ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | StandardPublishConfg | 否 | {     "propValueName": "标品弱管控",     "propValueCode": "2"   } | {     "propValueName": "标品弱管控",     "propValueCode": "2"   } |

---

## open.item.category.standard.search
**标品信息查询**

1、用途：该接口主要是用来查询标品的属性信息（关键属性、绑定属性（SPU属性）、标品图片）、标品ID、类目ID、类目路径、标品状态等
2、使用方法：
    方法1、输入 叶子类目ID + 标品ID
    方法2、输入 叶子类目ID + 关键属性信息
3、数据范围：该接口可以查询平台上所有审核通过的标品信息
Tips：
   1、可以通过接口（open.item.standard.apply.query）查询商家自己申报的标品信息，审核通过的标品可以直接使用
   2、关键属性信息的可以从接口（open.item.category.prop.standard.get）获取

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| standardId | Long | 否 | 171001 | 标品ID |
| leafCategoryId | Long | 否 | 23403 | 叶子类目ID |
| standardKeyPropList | StandardKeyProp[] | 否 | [     {       "propId": "25100",       "propName": "测试属性名",       "inputType": "RADIO",       "propValueId": "1067387300",       "propValueName": ""     },     {       "propId": "102",       "propName": "品牌",       "inputType": "RADIO",       "propValueId": "317218",       "propValueName": "测试品牌名"     }   ] | standardKeyPropList 代表标品关键属性： 输入内容是一个列表 propId：代表属性项ID propName：属性项名称 inputType：代表输入类型，默认为RADIO（单选），这个参数也可以不填，默认为单选 propValueId：属性值ID propValueName：属性值名称 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | StandardInfoForOpenApiDTO | 否 | {} | 搜索到的标品信息 |

---

## open.item.category.standard.search.spu
**标品信息查询（新）**

1、用途：该接口主要是用来查询标品的属性信息（关键属性、绑定属性（SPU属性）、标品图片）、标品ID、类目ID、类目路径、标品状态等
2、使用方法：
    方法1、输入 叶子类目ID + 标品ID
    方法2、输入 叶子类目ID + 关键属性信息
3、数据范围：该接口可以查询平台上所有审核通过的标品信息
Tips：
   1、可以通过接口（open.item.standard.apply.query）查询商家自己申报的标品信息，审核通过的标品可以直接使用
   2、关键属性信息的可以从接口（open.item.category.prop.standard.get）获取

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| standardId | Long | 否 | 1 | 标品ID |
| leafCategoryId | Long | 否 | 1 | 叶子类目ID |
| standardKeyPropList | List<StandardKeyPropForOpenApiDTO> | 否 | [] | 关键属性 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| baseRespInfo | ProductCommonResponseInfo | 否 | {} | baseRespInfo |
| standardInfo | StandardInfoForOpenApiDTO | 否 | {} | 标品信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |

---

## open.item.category.suggested.get
**获取商品类目预测结果**

1.根据商品图片、商品标题、商品描述信息获取推荐的发品类目和商家资质开通情况，最多返回三个推荐类目
2.每个商家每天最多使用2000次

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| imageUrls | String[] | 是 | ["https://u1-203.ecukwai.com/bs2/image-kwaishop-product/ITEM_IMAGE-11318492-acbe7dbb2c6348579f1d7bdaa1730003.jpg"] | 商品图片信息，至少包含一张图片且仅支持快手图片的URL |
| itemTitle | String | 是 | 矿泉水 | 商品标题 |
| itemDesc | String | 否 | 一瓶农夫山泉矿泉水，蕴含丰富的微量元素 | 商品描述 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | QueryCategoryDetailDTO[] | 否 | [] | 推荐类目信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 主要为上传请求的参数错误，具体描述信息可参考返回的error_msg，包括
1. 商家id<=0参数错误
2. 商品标题为空
3. 商品图片列表为空
4. 上传的图片不是快手图片 |
| 5007 | 黑名单用户暂无权限获取商品类目预测结果 |
| 802006 | APP已达到当天调用额度限制，请申请额度 |

---

## open.item.delete
**删除商品**

商品处于未上架状态时，允许删除商品

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| kwaiItemId | Number | 是 | 223423425 | 快手商品id |
| relItemId | Long | 否 | 123 | 外部商品id，仅供记录外部商品和快手商品对应关系 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | 商品正在售卖中不允许删除 | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 1成功 |
| error_msg | String | 否 | 商品正在售卖中不允许删除 | 商品正在售卖中不允许删除 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 定向人不能为空 |
| 300 | 商品准入未通过 |
| 400 | 请求参数非法 |
| 2052 | 商品目前状态不支持删除 |
| 2066 | 商品正在售卖中不允许删除 |
| 20059 | 操作频繁，请稍后重试 |
| 100002 | 商品不存在 |
| 100065 | 抱歉，系统繁忙，请稍后重试 |

---

## open.item.deleted.get
**查询7天内已删除的商品**

根据商品ID查询7天内已删除的商品

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 129387128431 | 商品ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Long | 否 | 1 | 错误码 |
| error_msg | String | 否 | success | 错误信息 |
| data | ItemGetResponseParam | 否 | {} | 商品详情 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 定向人不能为空 |

---

## open.item.delivery.time.update
**商品发货时效修改**

商品发货时效修改

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 1123123 | 商品ID |
| deliverGoodsInteralTime | Long | 否 | 345600 | 发货间隔时间，单位：秒，范围在[3,15天] 需要转换为秒 259200 为3天，deliverGoodsInteralTime和promiseDeliveryTime至少填一个且不能都填。填deliverGoodsInteralTime代码预售商品，填promiseDeliveryTime代表非预售商品。（如果需要取消请传 0 或 -1），需要注意具体预售时长会根据具体类目不同 |
| promiseDeliveryTime | Long | 否 | 172800 | 非预售商品承诺发货时间，单位：秒，取值86400,172800,分别代表24、48小时，deliverGoodsInteralTime和promiseDeliveryTime至少填一个且不能都填。填deliverGoodsInteralTime代码预售商品，填promiseDeliveryTime代表非预售商品。（如果需要取消请传 0 或 -1） |
| deliveryTimeMode | String | 是 | spot | 发货时效模式 spot：全部现货；presale：全部预售； |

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

## open.item.detail.images.update
**更新商品详情图片**

1.  最多只能传20张图片
2.  调用修改图片接口会触发商品送审

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| kwaiItemId | Number | 是 | 2233 | 快手商品 Id |
| detailImageUrls | List<String> | 否 | ["http://www.baidu.com/1", "http://www.baidu.com/2"] | 1. 请勿出现其它平台的信息水印查看图示； 2. 最多上传20张图片； 3. 单张图片大小不超过2M，支持png/jpeg/webp/bmp格式；  注意：会把传过来的图片信息更新到数据库，不填就相当于删除所有图片 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1：成功 |
| error_msg | String | 否 | success | 返回码描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 11 | 服务端错误 |
| 21 | 定向人不能为空 |
| 400 | 请求参数非法 |
| 100002 | 商品不存在 |
| 100014 | 图片数量有误 |
| 100043 | 上传图片失败 |
| 100070 | 下载图片失败 |

---

## open.item.detail.page.link
**获取商品详情页跳转链接**

根据商品id跳转到商品详情页，支持直接跳转商品详情页、跳转到直播间再打开商品详情页

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_shoplive,merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 4020357665756 | 商品id |
| type | Integer | 是 | 1 | 跳转类型，1：直接跳商详页 2：跳进直播间打开商详页 |
| itemProductClientInfo | ItemProductClientInfo | 是 | {} | 客户端信息 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | ItemLink | 否 | {} | data |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 11 | 服务端错误 |

---

## open.item.diagnosis.get
**获取商品质量分**

根据商品ID获取商品质量分，商品管理类目必须接入

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 100192929299 | 商品Id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | GetOpenApiItemDiagnosisResultResponse | 否 | {} | 返回体 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 定向人不能为空 |

---

## open.item.diagnosis.indicator.get
**获取商品诊断详情**

根据商品ID获取商品诊断详情

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | List<Long> | 否 | [     24791953773492,     24785298457492   ] | 商品ID列表 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| data | List<RenderForOpenApiDTO> | 否 | [] | 诊断详情 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 定向人不能为空 |

---

## open.item.edit
**编辑商品**

1.当商品状态处于”审核待修改“和”审核通过“状态时允许编辑，其他状态不允许编辑
2.商品在”通过“状态时，变更名称、详情和商品主图会触发审核
3.类目变更需要满足当前审核状态为”审核待修改“
4.返回值列举了当前商品编辑后所有有效的SkuId
5.多级规格商品修改时遵循和添加商品一致的规则，保持更新之后的商品规格是完整组合即可
6.若需要对sku规格和规格值进行排序，需指定skuList.skuProps.propSortNum和skuList.skuProps.propValueSortNum的值

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 402129219906 | 商品唯一Id |
| title | String | 否 | 夏季T恤 | 商品名称 |
| categoryId | Long | 否 | 1003 | 类目Id |
| imageUrls | String[] | 否 | ["http://www.baidu.com/1.jpg", "http://www.baidu.com/2.jpg"] | 商品主图，1. 最多上传9张图片 2. 单张图片大小不超过2M，支持png/jpeg/jpg格式 3.必须是快手平台图片url（外网图片链接可通过 open.item.image.upload 提前转换） |
| skuList | OpenApiUpdateSkuDTO[] | 否 | [{}] | sku信息列表。0 < 数量 <= 600 |
| itemVideoId | String | 否 | 321312 | 商品关联的短视频id |
| purchaseLimit | Boolean | 否 | true | 商品是否限购；true:限购，false:不限购 |
| limitCount | Integer | 否 | 99 | 商品限购数量，当purchaseLimit为true时，必填 |
| itemPropValues | ItemPropValue[] | 否 | [{}] | 商品类目属性，商品类目属性有必填项，必传。（注意：商品类目属性不允许重复） |
| details | String | 否 | 商品详情。0 < 长度 <= 1000 | 商品详情描述。0 < 长度 <= 1000个汉字(2000个字符) |
| detailImageUrls | List<String> | 否 | ["https://u1-203.ecukwai.com/bs2/image-kwaishop-product/ITEM_DETAIL_IMAGE-11318492-73183d77e78447c5ae349ce0f2890024.jpg", "https://u1-203.ecukwai.com/ufile/adsocial/4a6cad11-b25d-4d51-8fb7-c8a51530e587.jpg"] | 商品详情图，1. 单张图片大小不超过2M，支持png/jpeg/jpg格式；2. 必须为快手图片链接（外网图片链接可通过 open.item.image.upload 提前转换） |
| updateDetailImageUrls | Boolean | 否 | true | 是否更新商品详情图，detailImageUrls传[]，并且updateItemPropValues 传true 会清空商品详情图，（如果需要改商品详情图的话需要传true） |
| itemRemark | String | 否 | 商品备注 | 支持中文、英文和数字，最多10个汉字(20个字符） |
| serviceRule | ServiceRule | 否 | {} | 服务规则 |
| expressTemplateId | Long | 否 | 2801306 | 运费模板id |
| saleTimeFlag | Boolean | 否 | false | 是否定点开售，true为定点开售，false为正常售卖 |
| timeOfSale | Long | 否 | 1631001896457 | 定点开售时间，如果saleTimeFlag为true时此项必填 |
| payWay | Integer | 否 | 2 | 支付方式：1 货到付款 2 在线支付 3 在线支付和货到付款；默认2 目前OpenAPI端只支持「在线支付」方式 |
| updateItemPropValues | Boolean | 否 | false | 是否更新商品类目属性，itemPropValues传[]，并且updateItemPropValues 传true 会清空商品类目属性，如果商品类目属性有必填项会更新失败（如果需要改类目属性的话需要传true） |
| poiIds | List<Long> | 否 | [111,231] | 门店ID |
| whiteBaseImageUrl | String | 否 | "http://www.baidu.com/1.jpg" | 商品白底图，请上传格式为png/jpeg/jpg的图片，长宽比为1:1的图片，像素480*480px以上的图片，大小小于2M |
| transparentImageUrl | String | 否 | "http://www.baidu.com/1.png" | 商品透明图，请上传格式为png的图片，长宽比为1:1的图片，像素480*480px以上的图片，大小小于2M |
| shortTitle | String | 否 | 商品短标题 | 商品短标题长度必须大于4且小于20个字符（2-10汉字） |
| sellingPoint | String | 否 | 商品卖点 | 商品卖点长度必须大于8且小于24个字符（4-12汉字） |
| instructions | String | 否 | 使用说明 | 使用说明，非必传，约定字符限制400个中文字长度以内。空行数量10行以内。 |
| saveShelfItemQualificationData | List<QualificationDataDTO> | 否 | [] | 商品资质 |
| updateItemQualification | Boolean | 否 | false | 是否更新商品资质信息 |
| spuId | Long | 否 | 123456 | 标品ID，标品强管控类目必填，标品弱管控类目非必填，标品不管控或未配置类目不允许填写 |
| updateThreeQuartersImageUrls | Boolean | 否 | true | 是否更新3:4主图 |
| threeQuartersImageUrls | List<String> | 否 | ["https://u1-203.ecukwai.com/bs2/image-kwaishop-product/ITEM_DETAIL_IMAGE-11318492-73183d77e78447c5ae349ce0f2890024.jpg", "https://u1-203.ecukwai.com/ufile/adsocial/4a6cad11-b25d-4d51-8fb7-c8a51530e587.jpg"] | 3:4主图 |
| itemVideo | ItemVideoProto | 否 | {} | 商品视频商品视频（优先从 itemVideoId 字段取快手短视频 ID，再从当前字段取视频信息） |
| sizeChartTemplateId | Long | 否 | 1 | 尺码模板ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | AddItemResponseParam | 否 | {} | 返回内容 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1240241 | 当前入参的relItemId：{0}已被其他商品使用，不能重复创建 |
| 1060010 | 服务出小差了，请稍后重试~ |
| 1241035 | 质检认证SKU库存不合法 |
| 1220003 | 当前商品类型暂不支持在openApi编辑 |
| 1240112 | 当前类目要求商品必须支持「服务承诺-{0}」，请设置「服务承诺-{0}」 |
| 1240111 | 当前类目要求商品不支持「服务承诺-{0}」，请勿设置「服务承诺-{0}」 |
| 1241030 | 此类目不支持选择标品进行发布，请勿填写标品ID |
| 1241031 | 此类目要求必须选择标品进行发布，请填写标品ID |
| 1240068 | 此类目要求必须选择标品进行发布，否则无法提交。根据您填写的属性，未匹配到标品，请您确认属性信息是否填写有误，或在PC端申请新增标品信息。 |
| 1240069 | 标品已禁用，不能发布该类商品 |

---

## open.item.get
**获取商品详情**

根据商品id获取商家的商品详情，不返回已删除的商品

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| kwaiItemId | Long | 是 | 111 | 商品ID |
| supportNegativeStock | Boolean | 否 | false | supportNegativeStock 是否查询负库存 是 返回负库存 否 返回0 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 错误码 |
| error_msg | String | 否 | success | 错误信息 |
| data | ItemGetResponseParam | 否 | {} | 商品详情数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 11 | 服务异常 |
| 14 | 参数不能为空 |
| 21 | 参数错误 |

---

## open.item.image.upload
**上传商品图片**

上传商品主图或商品详情图
注：Content-Type必须为multipart/form-data;charset=utf-8，否则会被拦截

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| imgUrl | String | 是 | https://p3.eckwai.com/bs2/image-kwaishop-product/item-2165719678-2c988f60f4b94555beff4c7d5bdaaa75.jpg | 图片原始url |
| imgBytes | Bytes | 是 | 图片字节数组 | Content-Type必须使用multipart/form-data;charset=utf-8传入数据，此字段为参数顶层，按照图片字节数组（不是base64）方式传入。可以点击[上传商品图片接口请求示例@https://www.postman.com/kwaixiaodian/workspace/openkwaixiaodian/request/30045324-74202ff8-aaf8-4b45-a25d-8a074d717e0a?ctx=documentation]查看 |
| uploadType | Integer | 是 | 1 | 1（商品主图）、 2（商品详情图）、 3（sku图片）、 4（类目属性图片）、 5（商品白底图，请上传格式为png/jpeg/jpg的图片，长宽比为1:1的图片，像素480*480px以上的图片，大小小于2M）、 6（商品透明图，请上传格式为png的图片，长宽比为1:1的图片，像素480*480px以上的图片，大小小于2M）、 9（标品图片） |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | ImageInfo | 否 | {} | 图片信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 11 | 图片格式仅支持png/jpeg/webp/bmp格式 |
| 400 | 请求参数非法 |
| 10076 | 白底图格式不满足 |
| 10077 | 透明图格式不满足 |
| 10078 | 素材图图片比例不是1:1 |
| 10079 | 素材图像素小于480*480 |
| 10080 | 素材图格式不满足 |
| 100002 | 商品不存在 |
| 100003 | 商品id不合法 |
| 100083 | 图片流读取异常 |
| 2130021 | 图片类型有误 |

---

## open.item.list.get
**查询商品列表**

分页查询商家的商品列表信息，每页返回数最多为100，推荐值为20。

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| kwaiItemId | Long | 否 | 401936319911 | 快手商品id |
| relItemId | Long | 否 | 401936319923 | 外部商品Id.如kwaiItemId未传，但relItemId传了，将会按照appkey+relItemId查询 |
| itemStatus | Integer | 否 | 1 | 商品状态。不传kwaiItemId和relItemId时才会生效 1-正常  目前接口只支持1-正常（商品状态1是指未删除的商品） |
| itemType | Integer | 否 | 1 | 商品类型。不传kwaiItemId和relItemId时才会生效                  1-自建商品 |
| pageNumber | Integer | 否 | 1 | 0 < 数值 < totalPage |
| pageSize | Integer | 否 | 10 | 推荐值20，范围为10～100，超过100或不传默认取100 |
| onOfflineStatus | Integer | 否 | 1 | 上下架条件，目前仅支持查询1（上架）商品 |
| supportNegativeStock | Boolean | 否 | false | 是否支持负库存查询 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | GetItemListResponseParam | 否 | {} | 商品列表返回data,注:如果传了relItemId,返回参数类型为ShelfItemInfoResponseParam,否则返回GetItemListResponseParam |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 定向人不能为空 |
| 500 | 服务端异常 |
| 100002 | 商品不存在 |

---

## open.item.main.pic.video.apply
**应用主图视频至商品**

应用主图视频至商品

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 24536334004492 | 商品 ID |
| videoId | String | 是 | 15b789a67c05fb5a | 视频 ID |
| videoType | Integer | 是 | 1 | 视频类型，1-本地上传视频 2-快手短视频 |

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

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1140002 | 操作频繁，请等待5s后重试 |
| 1010040 | 商品ID必须大于0 |
| 1010179 | 视频类型非法 |
| 1240059 | 商品关联的短视频id不合法 |

---

## open.item.main.pic.video.delete
**删除商品主图视频**

删除商品主图视频

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 24536334004492 | 商品 ID |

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

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1140002 | 操作频繁，请等待3s后重试 |
| 5110001 | 商品不存在 |
| 1010040 | 商品ID必须大于0 |
| 4110002 | 主图视频删除失败 |

---

## open.item.material.detail.get
**查询商品素材详情**

查询商品素材详情

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| materialId | Long | 是 | 1458792 | 素材 ID |
| materialUploadType | Integer | 是 | 1 | 商品素材上传类型：1 商品视频 |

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
| data | ItemMaterialDetailProto | 否 | {} | 商品素材详情 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1140002 | 操作频繁，请等待3s后重试 |
| 1010168 | 视频素材ID必须大于0 |
| 1010302 | 素材上传类型非法 |
| 1010180 | 无权限认领其他用户视频 |
| 2110042 | 查询视频信息异常 |

---

## open.item.material.upload.token.issue
**签发商品素材上传令牌**

签发商品素材上传令牌

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| materialUploadType | Integer | 是 | 1 | 商品素材上传类型：1 商品视频 |
| fileName | String | 否 | 透镜雾灯灯光效果视频LED大灯效果.mp4 | 素材文件名。非必传，如果不传系统将自动根据当前时间生成文件名，如"20250527114242.mp4"。 |
| fileLength | Long | 否 | 2127465 | 素材文件大小（单位字节）。非必传，用于系统校验素材大小。如果传入，系统在签发上传令牌时即可快速校验大小非法的素材。如果不传，系统将在完成素材上传时校验视频大小。 |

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
| data | ItemMaterialUploadToken | 否 | {} | 商品素材上传令牌 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 2110088 | 上传令牌签发异常 |
| 1010172 | 视频文件大小必须不能小于 0 |
| 1010302 | 素材上传类型非法 |
| 1140002 | 操作频繁，请等待3s后重试 |
| 1010171 | 视频文件名不能大于 200 个字符 |
| 1010173 | 视频文件大小不能小于1KB |
| 1010174 | 视频文件大小不能大于200MB |
| 2110089 | 上传令牌签发失败 |
| 2110090 | 上传令牌签发为空 |
| 2110042 | 上传令牌保存失败 |

---

## open.item.material.upload.token.verify
**解析校验素材上传令牌**

解析校验素材上传令牌

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| token | String | 是 | uYDEcgMcr-hiRPiowfdtMBrH51QPZPEeVQ4RGoJJonS9ag | 上传令牌 |
| materialUploadType | Integer | 是 | 1 | 商品素材上传类型：1 商品视频 |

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
| data | ItemMaterialTokenVerifyResult | 否 | {} | 上传令牌解析结果 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1140002 | 操作频繁，请等待 3s 后重试 |
| 1010186 | 视频认领凭证不能为空 |
| 1010302 | 素材上传类型非法 |
| 2110096 | 系统内部验证Token异常 |
| 2110097 | 系统内部验证Token返回为空 |
| 1010166 | 当前 Token 不存在上传记录 |
| 1010180 | 无权限认领其他用户视频 |
| 2110091 | 素材ID生成异常（可能原因为视频未上传完成） |
| 2110092 | 素材ID生成失败 |
| 2110093 | 素材ID生成为空 |
| 2110042 | 更新视频上传状态异常 |

---

## open.item.new
**新增商品**

商家每天创建商品的个数上限为500个，超过当天商品铺货上限时请勿重试

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| title | String | 是 | 黑色T恤 | 商品名称 |
| relItemId | Long | 是 | 16231231243212 | 外部商品id，仅供记录外部商品和快手商品对应关系； 注意：外部商品id不可与历史新建商品重复 |
| categoryId | Long | 是 | 1003 | 类目id |
| imageUrls | String[] | 是 | [] | 商品主图，1. 最少上传1张图片，最多上传9张图片 2. 单张图片大小不超过2M，支持png/jpeg/jpg格式 3.必须是快手平台图片url（外网图片链接可通过 open.item.image.upload 提前转换） |
| skuList | OpenApiAddSkuDTO[] | 是 | [{}] | sku信息列表。0 < 数量 <= 600 |
| purchaseLimit | Boolean | 否 | true | 是否限购，默认不限购 |
| limitCount | Long | 否 | 99 | 商品限购数量。purchaseLimit为true时，限购数量必填 |
| itemPropValues | AddItemPropValue[] | 否 | [{}] | 商品类目属性，商品类目属性有必填项，必传。（注意：类目属性不允许重复） |
| details | String | 是 | 商品详情。0 < 长度 <= 1000 | 商品详情描述。0 < 长度 <= 1000个汉字(2000个字符) |
| detailImageUrls | List<String> | 是 | ["https://u1-203.ecukwai.com/bs2/image-kwaishop-product/ITEM_DETAIL_IMAGE-11318492-73183d77e78447c5ae349ce0f2890024.jpg", "https://u1-203.ecukwai.com/ufile/adsocial/4a6cad11-b25d-4d51-8fb7-c8a51530e587.jpg"] | 商品详情图，1. 至少上传 1 张；2. 最多上传50张；3. 单张图片大小不超过2M，支持png/jpeg/jpg格式；4. 必须为快手图片链接（外网图片链接可通过 open.item.image.upload 提前转换） |
| stockPartner | Boolean | 否 | false | 是否分仓，默认为false |
| itemRemark | String | 否 | 商品备注 | 支持中文、英文和数字，最多10个汉字(20个字符） |
| serviceRule | ServiceRule | 是 | {} |  服务规则 |
| expressTemplateId | Long | 是 | 0 | 运费模板id |
| saleTimeFlag | Boolean | 否 | false | 是否定点开售，默认为false |
| timeOfSale | Long | 否 | 1631001896457 | 定点开售时间，如果开启定点开售必填 |
| payWay | Integer | 否 | 2 | 支付方式：1 货到付款 2 在线支付 3 在线支付和货到付款；默认2 目前OpenAPI端只支持「在线支付」方式 |
| multipleStock | Boolean | 否 | false | 是否是多仓库存模式，默认是false |
| poiIds | List<Long> | 否 | [111,231] | 门店ID |
| whiteBaseImageUrl | String | 否 | "http://www.baidu.com/1.jpg" | 商品白底图，请上传格式为png/jpeg/jpg的图片，长宽比为1:1的图片，像素480*480px以上的图片，大小小于2M |
| transparentImageUrl | String | 否 | "http://www.baidu.com/1.png" | 商品透明图，请上传格式为png的图片，长宽比为1:1的图片，像素480*480px以上的图片，大小小于2M |
| shortTitle | String | 否 | 商品短标题 | 商品短标题长度必须大于4且小于20个字符（2-10汉字） |
| sellingPoint | String | 否 | 商品卖点 | 商品卖点长度必须大于8且小于24个字符（4-12汉字） |
| instructions | String | 否 | 使用说明 | 使用说明,非必传，约定字符限制400个中文字长度以内。空行数量10行以内。 |
| saveShelfItemQualificationData | List<QualificationDataDTO> | 否 | [] | 商品资质数据 |
| offShoreMode | Integer | 否 | 2 | 离岛模式（目前仅支持离岛补购）；1:离岛补购；2:离岛免税 |
| spuId | Long | 否 | 123456 | 标品ID，标品强管控类目必填，标品弱管控类目非必填，标品不管控或未配置类目不允许填写 |
| itemVideoId | String | 否 | 1234456789 | 短视频ID |
| threeQuartersImageUrls | List<String> | 否 | ["https://u1-203.ecukwai.com/bs2/image-kwaishop-product/ITEM_DETAIL_IMAGE-11318492-73183d77e78447c5ae349ce0f2890024.jpg", "https://u1-203.ecukwai.com/ufile/adsocial/4a6cad11-b25d-4d51-8fb7-c8a51530e587.jpg"] | 3:4主图 |
| itemVideo | ItemVideoProto | 否 | {} | 商品视频（优先从 itemVideoId 字段取快手短视频 ID，再从当前字段取视频信息） |
| sizeChartTemplateId | Long | 否 | 1 | 尺码模板ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | AddItemResponseParam | 否 | {} | 新增商品返回数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1240241 | 当前入参的relItemId：{0}已被其他商品使用，不能重复创建 |
| 1060010 | 服务出小差了，请稍后重试~ |
| 1220006 | 抱歉，您正在关店流程中，无法新增商品 |
| 1241035 | 质检认证SKU库存不合法 |
| 1220007 | 今日新增商品数量达到上限 |
| 1240112 | 当前类目要求商品必须支持「服务承诺-{0}」，请设置「服务承诺-{0}」 |
| 1240111 | 当前类目要求商品不支持「服务承诺-{0}」，请勿设置「服务承诺-{0}」 |
| 1241030 | 此类目不支持选择标品进行发布，请勿填写标品ID |
| 1241031 | 此类目要求必须选择标品进行发布，请填写标品ID |
| 1240068 | 此类目要求必须选择标品进行发布，否则无法提交。根据您填写的属性，未匹配到标品，请您确认属性信息是否填写有误，或在PC端申请新增标品信息。 |
| 1240069 | 标品已禁用，不能发布该类商品 |

---

## open.item.new.precheck
**新增商品预校验**

商家新增商品前，可以进行店铺与类目维度的前置发品规则预校验

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| leafCategoryId | Long | 否 | 123 | 商品叶子类目id（非必填，不传则不校验类目相关规则） |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | 成功 | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 1成功 |
| error_msg | String | 否 | 成功 | 错误信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1220157 | 抱歉，您的店铺不存在，无法新增商品 |
| 1220006 | 抱歉，您正在关店流程中，无法新增商品 |
| 1220009 | 亲爱的商家您好，因为您未开通支付宝和微信收款账户，暂时无法发品 |
| 1220012 | 您已被负向处罚，商品不可操作 |
| 1220007 | 今日新增商品数量达到上限 |
| 1220008 | 亲爱的商家，您好。因为您当前在售商品数量为xx个，已经达到平台xx个上限，故无法再发布商品 |
| 1220034 | 由于类目调整，当前商品所属类目无法查询到 |
| 1220035 | 非叶子类目 |
| 1220036 | 类目状态不可用 |
| 1220049 | 抱歉，您所发布的类目暂未开放 |
| 1220056 | 由于类目调整，当前商品所属类目已被隐藏 |
| 1220027 | 您选择的类目需要定向邀请开通 |
| 1220028 | 您选择的类目在当前店铺类型暂不开放 |
| 1220030 | （线上定邀）您选择的类目需要定向邀请开通 |
| 1220032 | 您暂无该类目的经营权限 |
| 1220038 | 当前类目已被管控，不可操作商品 |
| 1220040 | 未获得类目售卖资格 |
| 1220043 | 您选择的商品类目所需资质xxx |
| 1220044 | 您选择的类目需要补缴xxx保证金 |
| 1220046 | 您选择的商品类目仅限定签约入仓后发布 |
| 1220132 | 开放平台不允许新增/编辑虚拟类目商品 |

---

## open.item.open.item.standard.correct.spu
**纠错标品（新）**

纠错标品

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| standardId | Long | 是 | 1 | 标品ID |
| keyPropDto | List<KeyPropOpenApiDTO> | 否 | [] | 关键属性 |
| modifyReason | String | 是 | 1 | 纠错原因 |
| standardImage | List<String> | 否 | [  "https://kcdn.staging.kuaishou.com/bs2/image-kwaishop-product/STANDARD_IMAGE-88888888-dda4ca2144b94ac6b8d5e5c96154b8dd.jpg" ] | 标品图片：最多上传上传9张，有的标品不支持标品图片上传，这个需要根据查询标品模版确认 注意：标品图片必须是快手图片！ |
| standardOtherImages | String | 否 | other | 其他图片 |
| modifyImageUrl | String | 否 | https://kcdn.staging.kuaishou.com/bs2/image-kwaishop-product/STANDARD_IMAGE-88888888-dda4ca2144b94ac6b8d5e5c96154b8dd.jpg | 纠错图片（注意：标品图片必须是快手图片！） |
| operatorSource | Integer | 否 | 1 | 操作源 |
| categoryId | Long | 是 | 1 | 类目ID |
| userId | Long | 否 | 1 | 用户ID |
| spuPropDto | List<SPUPropOpenApiDTO> | 否 | [] | spu属性 |
| standardApplyId | Long | 否 | 1 | 标品申报ID |
| standardName | String | 否 | 1 | 标品名 |
| bizIdentityCode | String | 否 | 1 | bizIdentityCode |
| rootBizIdentityCode | String | 否 | 1 | rootBizIdentityCode |
| applyType | Integer | 否 | 1 | 申请类型 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 结果 |
| baseRespInfo | ProductCommonResponseInfo | 否 | {} | RPC调用结果 |
| correctResult | String | 否 | 申请纠错标品提交成功，可在「快手小店PC端-商品管理-标品管理」查看审核进度。 | 纠错结果 |
| error_msg | String | 否 | success | 错误信息 |

---

## open.item.qualification.collection.config
**获取商品资质采集配置**

根据当前叶子类目ID获取当前类目是否需要采集相关资质以及资质配置信息

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| categoryId | Long | 是 | 1234 | 叶子类目ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | List<OpenApiQualificationMetaConfigDTO> | 否 | [] | 结果 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 400 | 请求参数非法 |
| 9003 | 查询类目特征属性异常 |

---

## open.item.saleprop.rule
**商品销售属性填写规则**

商品发布&编辑时，拉取销售属性填写限制

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| categoryId | Long | 是 | 1003 | 类目id |
| spuId | Long | 否 | 123456 | 如果是标品发品流程，需要传入标品id |
| itemId | Long | 否 | 1123123 | 商品id，新发时传0 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 20042 | 子返回码 |
| sub_msg | String | 否 | "这是一个错误信息" | 子返回信息 |
| result | Integer | 否 | 20042 | 返回码，1成功 |
| error_msg | String | 否 | "这是一个错误信息" | 错误信息 |
| data | OpenApiSalePropConfigModelProto | 否 | {} | 销售属性填写规则结构体定义 |

---

## open.item.shelf.status.update
**商品上下架管理**

1.商品审核状态为通过后，才允许操作商品上架
2.更改商品的信息都不需要先下架商品，可使用所有编辑商品相关的API实现变更，详情见[《已上架商品免审编辑说明》@https://open.kwaixiaodian.com/announcement/detail?cateId=2&pageSign=1628a001aa6be4179348436ccc0f8c641652671830118]
3.勿频繁操作商品上下架，会影响商品自营和分销效果

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| kwaiItemId | Number | 是 | 2342352324 | 快手商品 Id |
| shelfStatus | Integer | 是 | 1 | 商品上架状态。0:下架； 1:上架。 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 返回码描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 11 | 服务端错误 |
| 21 | 定向人不能为空 |
| 300 | 商品准入未通过 |
| 400 | 请求参数非法 |
| 2007 | 商品当前状态不允许进行操作 |
| 2045 | 商品属性版本号必须包含一个版本 |
| 2046 | 商品属性校验服务异常 |
| 2055 | 商品标题和主图被锁定 |
| 2066 | 商品正在售卖中不允许删除 |
| 2099 | 在售数量超出限制 |
| 3101 | 品牌资质正在审核中 |
| 3102 | 品牌资质审核未通过 |
| 3103 | 品牌资质已失效 |
| 3104 | 品牌资质未关联 |
| 3105 | 品牌数据异常 |
| 3106 | 品牌数据异常 |
| 100002 | 商品不存在 |
| 100003 | 商品id不合法 |
| 100022 | 上下架状态参数不合法 |
| 100023 | 商品尚未通过审核 |
| 100038 | 无法更新闪电购商品状态 |
| 100065 | 抱歉，系统繁忙，请稍后重试 |
| 100069 | 抱歉，您的店铺已关闭，无法上架商品 |

---

## open.item.size.chart.group.list.get
**获取尺码分组列表**

获取尺码分组列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item_basic,merchant_item`
- 授权角色: 商家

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
| data | List<SizeChartGroup> | 否 | [] | 尺码数据 |

---

## open.item.size.chart.template.add
**创建尺码模板**

创建尺码模板

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item_basic,merchant_item`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| sizeChart | AddSizeChartParam | 是 | {} | 新增尺码数据 |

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
| data | AddSizeChartTemplateRes | 否 | {} | 新增尺码结果数据 |

---

## open.item.size.chart.template.delete
**删除尺码模板**

删除尺码模板

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item_basic,merchant_item`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| sizeChartId | Long | 是 | 1 | 尺码模板ID |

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

## open.item.size.chart.template.edit
**编辑尺码表模板**

编辑尺码表模板

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item_basic,merchant_item`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| sizeChart | SizeChartParam | 是 | {} | 尺码数据 |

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

## open.item.size.chart.template.get
**查询尺码模板**

查询尺码模板

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item_basic,merchant_item`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| sizeChartId | Long | 是 | 1 | 尺码表模板ID |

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
| data | SizeChartTemplateRes | 否 | { "sizeChart":{} } | 尺码表模板查询返回数据 |

---

## open.item.size.chart.template.list.get
**同一尺码模板类型下的尺码模板列表获取**

同一尺码模板类型下的尺码模板列表获取

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| templateTypePropValueId | Long | 是 | 1 | 尺码表模板类型ID |
| pageNum | Integer | 是 | 1 | 页码 |
| pageSize | Integer | 是 | 10 | 页大小 |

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
| data | SizeChartTemplateListRes | 否 | {} | 尺码表模板列表 |

---

## open.item.size.chart.template.meta.get
**获取尺码元数据模板**

获取尺码元数据模板

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item_basic,merchant_item`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| categoryId | Long | 是 | 1 | 类目ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_message | String | 否 | 成功 | 返回描述，成功 |
| data | SizeChartTemplateMetaDTO | 否 | {} | 尺码模板元数据 |

---

## open.item.sku.goods.relation.add
**新增sku货品关联关系**

新增sku与货品关联关系

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 113986943059 | 商品ID |
| skuGoodsRelation | SkuGoodsRelationParam[] | 是 | [{}] | sku与货品关联信息 |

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
| 21 | 定向人不能为空 |
| 2072 | 您选择的商品类目需要补充资质 |
| 2073 | 您选择的商品类目需要补充资质 |
| 2074 | 类目不存在 |
| 2802 | 当前所选货品已被锁定 |
| 2805 | 该商品存在预留库存，不允许切换库存模式 |

---

## open.item.sku.goods.relation.delete
**删除sku货品关联关系**

删除sku与货品关联关系

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 113986943059 | 商品ID |
| skuGoodsRelation | SkuGoodsRelationParam[] | 是 | [{}] | sku与货品关联信息 |
| updateItemStockModel | Boolean | 否 | false | 是否将库存模式切换到商品库存模式 |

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
| 21 | 定向人不能为空 |

---

## open.item.sku.goods.relation.get
**获取sku货品关联关系**

根据skuId获取sku与货品关联关系

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| skuId | Long[] | 是 | [] | skuId |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | SkuGoodsRelationDTO[] | 否 | [] | sku货品关联信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 定向人不能为空 |
| 500 | 服务端异常 |

---

## open.item.sku.goods.relation.update
**更新sku货品关联关系**

更新sku与货品关联关系

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 113986943059 | 商品ID |
| skuGoodsRelation | SkuGoodsRelationParam[] | 是 | [{}] | sku与货品关联信息 |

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
| 21 | 定向人不能为空 |
| 2073 | 您选择的商品类目需要补充资质 |
| 2074 | 货品未与商家建立供货关系 |
| 2802 | 当前所选货品已被锁定 |

---

## open.item.sku.list.get
**查询商品sku列表**

根据商品id查询商家的商品sku列表全量信息

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| kwaiItemId | Long | 是 | 402129219906 | 快手商品id |
| relSkuId | Number | 否 | 308307802906 | 外部sku id |
| skuStatus | Integer | 否 | 1 | 状态，1，正常(仅支持状态1) |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | 成功 | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1：成功 |
| error_msg | String | 否 | 成功 | 错误信息 |
| data | GetSkuListResponseParam | 否 | {} | 返回值data |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 定向人不能为空 |
| 400 | 请求参数非法 |

---

## open.item.sku.price.update
**更新在线商品价格**

price为long

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| itemId | Long | 是 | 89878666786 | 商品ID |
| price | Long | 是 | 10000 | 价格 |
| skuId | Long | 是 | 98786767686 | skuId |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码1成功 |
| error_msg | String | 否 | success | error_msg |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 21 | 定向人不能为空 |
| 400 | 请求参数非法 |
| 2053 | 商品锁定目前不支持修改 |
| 9003 | 查询类目特征属性异常 |
| 20038 | 商品ID和skuid关系不合规 |
| 100002 | 商品不存在 |
| 100003 | 商品id不合法 |
| 100042 | skuId不合法 |

---

## open.item.sku.stock.update
**更新在线商品库存**

1.更新逻辑为增量更新，在原有的库存数量上进行增减
a.如原有库存为10，要更新库存为18，skuChangeStock值为8，changeType为1(增加库存)；
b.如原有库存为10,要更新库存为7，skuChangeStock值为3，changeType为2（减少库存）；

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| kwaiItemId | Number | 是 | 402129219906 | 快手商品id |
| skuId | Number | 是 | 308307804906 | 快手skuId |
| skuChangeStock | Number | 是 | 200 | 库存变更数量（取值范围：大于 0 小于 9999999，且当前库存+ skuChangeStock 不能大于 9999999） |
| changeType | Number | 是 | 1 | 变更类型，1-增加   2-减少 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1：成功 |
| error_msg | String | 否 | success | 返回码描述 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 11 | 服务端错误 |
| 6102 | 可售库存不足 |
| 20038 | 商品ID和skuid关系不合规 |
| 100002 | 商品不存在 |
| 100003 | 商品id不合法 |
| 100019 | sku库存信息不合法 |
| 100042 | skuId不合法 |
| 100086 | 暂不支持该操作 |

---

## open.item.standard.apply
**申报标品**

1、用途：该接口主要用来进行标品申报，提交请求后等待运营审核即可，审核通过的标品可以用来进行标品的发布
2、接口调用说明：
  用户需要传入类目ID、关键属性、补充属性（SPU属性）以及标品图片（可不填，如果配置了标品图片必填那就必须填写）这四部分信息即可完成标品的申报
3、参数说明
  3.1 categoryId：类目ID，该类目必须是标品管控类目（强、弱管控均可）
  3.2 keyPropList：关键属性信息（必填）
  3.3 spuPropList：补充属性信息
  3.4 standardImages：标品图片（图片必须是快手图片，见Tips3）
Tips：
  1、获取属性信息（关键、补充属性）以及填写规则：open.item.category.prop.standard.get
  2、属性值信息：open.item.category.prop.value.search 
  3、转化为快手图片：open.item.image.upload

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| keyPropList | List<KeyPropOpenApiDTO> | 是 | [] | 关键属性信息 |
| categoryId | Long | 是 | 1 | 叶子类目ID（类目ID必填） |
| spuPropList | List<SPUPropOpenApiDTO> | 否 | [] | SPU属性信息 |
| standardImages | List<String> | 否 | [  "https://kcdn.staging.kuaishou.com/bs2/image-kwaishop-product/STANDARD_IMAGE-88888888-dda4ca2144b94ac6b8d5e5c96154b8dd.jpg?bp=10180" ] | 标品图片：最多上传上传9张，有的标品不支持标品图片上传，这个需要根据查询标品模版确认 注意：标品图片必须是快手图片！ |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| applyResult | String | 否 | 申请新建标品提交成功，可在「快手小店PC端-商品管理-标品管理」查看审核进度。 | 最终的申报结果 |

---

## open.item.standard.apply.query
**搜索标品申报列表**

1、用途：该接口用来查询商家自己申报以及纠错的标品信息（关键、绑定属性、标品图片、类目路径等），审核通过的标品可以用来发品
2、接口调用：输入类目ID、以及其他的相关条件即可分页批量查询用户自己申报纠错的标品

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| categoryId | List<Long> | 否 | [23402,23403] | 叶子类目id列表 |
| standardStatus | Integer | 否 | 1 | 标品状态(-1: 全部，1: 启用，2: 禁用) |
| standardName | String | 否 | 华为 | 标品名称 |
| applyType | Integer | 否 | 1 | 申报类型（-1: 全部，1: 申报记录，2: 纠错记录） |
| standardAuditStatus | Integer | 否 | 1 | 标品审核状态（-1: 全部，1: 审核中，2: 审核通过，3: 审核驳回） |
| limit | Integer | 否 | 10 | 分页使用，一页数据量 |
| cursor | Integer | 否 | 0 | 分页使用，开始位置 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| standardApplyInfoOpenApi | List<StandardApplyInfoForOpenApi> | 否 | [{}] | 标品申报信息 json格式 |
| cursor | Integer | 否 | 0 | 分页信息 |
| total | Integer | 否 | 15 | 数据总量 |

---

## open.item.standard.apply.query.spu
**搜索标品申报列表（新）**

1、用途：该接口用来查询商家自己申报以及纠错的标品信息（关键、绑定属性、标品图片、类目路径等），审核通过的标品可以用来发品
2、接口调用：输入类目ID、以及其他的相关条件即可分页批量查询用户自己申报纠错的标品

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| cursor | Integer | 否 | 0 | 分页查询使用 |
| categoryId | List<Long> | 否 | [23402,23403] | 叶子类目id列表 |
| userId | Long | 否 | 1 | 商家id |
| standardStatus | Integer | 否 | 1 | 标品状态(-1: 全部，1: 启用，2: 禁用) |
| standardAuditStatus | Integer | 否 | 2 | 标品审核状态（-1: 全部，1: 审核中，2: 审核通过，3: 审核驳回） |
| limit | Integer | 否 | 10 | 分页使用，一页数据量 |
| standardName | String | 否 | 华为 | 标品名称 |
| applyType | Integer | 否 | 1 | 申报类型（-1: 全部，1: 申报记录，2: 纠错记录） |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| cursor | Integer | 否 | 0 | 分页查询使用 |
| baseRespInfo | ProductCommonResponseInfo | 否 | {} | rpc调用是否成功 |
| total | Long | 否 | 10 | 数据总数 |
| standardApplyInfoOpenApi | List<StandardInfoForOpenApiDTO> | 否 | [{}] | 申报信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |

---

## open.item.standard.apply.spu
**申报标品（新）**

1、用途：该接口主要用来进行标品申报，提交请求后等待运营审核即可，审核通过的标品可以用来进行标品的发布
2、接口调用说明：
  用户需要传入类目ID、关键属性、补充属性（SPU属性）以及标品图片（可不填，如果配置了标品图片必填那就必须填写）这四部分信息即可完成标品的申报
3、参数说明
  3.1 categoryId：类目ID，该类目必须是标品管控类目（强、弱管控均可）
  3.2 keyPropList：关键属性信息（必填）
  3.3 spuPropList：补充属性信息
  3.4 standardImages：标品图片（图片必须是快手图片，见Tips3）
Tips：
  1、获取属性信息（关键、补充属性）以及填写规则：open.item.category.prop.standard.get
  2、属性值信息：open.item.category.prop.value.search 
  3、转化为快手图片：open.item.image.upload

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| keyPropDto | List<KeyPropOpenApiDTO> | 是 | [] | 关键属性 |
| categoryId | Long | 是 | 1 | 类目ID |
| spuPropDto | List<SPUPropOpenApiDTO> | 否 | [] | spu属性 |
| standardImage | List<String> | 否 | [  "https://kcdn.staging.kuaishou.com/bs2/image-kwaishop-product/STANDARD_IMAGE-88888888-dda4ca2144b94ac6b8d5e5c96154b8dd.jpg?bp=10180" ] | 标品图片：最多上传上传9张，有的标品不支持标品图片上传，这个需要根据查询标品模版确认 注意：标品图片必须是快手图片！ |
| standardOtherImages | String | 否 | "{\"copyright\":[\"https://kcdn.staging.kuaishou.com/bs2/image-kwaishop-product/STANDARD_IMAGE-88888888-ea91cc22cace43f2994f34b469a49b62.jpg?bp=10180&kwai-not-alloc=19\"],\"label\":[\"https://kcdn.staging.kuaishou.com/bs2/image-kwaishop-product/STANDARD_IMAGE-88888888-ea91cc22cace43f2994f34b469a49b62.jpg?bp=10180&kwai-not-alloc=19\"]}" | 其他图片 注意：图片必须是快手图片！ |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| baseRespInfo | ProductCommonResponseInfo | 否 | {} | rpc调用结果 |
| error_msg | String | 否 | success | 错误信息 |
| applyResult | String | 否 | 申请新建标品提交成功，可在「快手小店PC端-商品管理-标品管理」查看审核进度。 | 最终的申报结果 |

---

## open.item.standard.correct
**纠错标品**

纠错标品

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| keyPropList | List<KeyPropOpenApiDTO> | 否 | [] | 关键属性信息 |
| categoryId | Long | 是 | 2345 | 类目ID 必填 |
| spuPropList | List<SPUPropOpenApiDTO> | 否 | [] | SPU属性信息 |
| standardId | Long | 是 | 23405 | 要纠错的标品ID 必填 |
| modifyReason | String | 是 | 1 | 纠错原因 |
| modifyImageUrl | String | 否 | https://kcdn.staging.kuaishou.com/bs2/image-kwaishop-product/STANDARD_IMAGE-88888888-dda4ca2144b94ac6b8d5e5c96154b8dd.jpg | 纠错图片（注意：标品图片必须是快手图片！） |
| standardImages | List<String> | 否 | [  "https://kcdn.staging.kuaishou.com/bs2/image-kwaishop-product/STANDARD_IMAGE-88888888-dda4ca2144b94ac6b8d5e5c96154b8dd.jpg" ] | 标品图片：最多上传上传9张，有的标品不支持标品图片上传，这个需要根据查询标品模版确认 注意：标品图片必须是快手图片！ |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| correctResult | String | 否 | 申请纠错标品提交成功，可在「快手小店PC端-商品管理-标品管理」查看审核进度。 | 纠错结果 |

---

## open.item.video.caption.edit
**修改商品视频标题**

修改商品视频标题

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| videoId | String | 是 | 15b789a67c05fb5a | 视频 ID |
| videoType | Integer | 是 | 1 | 视频类型，1-本地上传视频 2-快手短视频。只在 videoType=1时传入有效。 |
| caption | String | 是 | 透镜雾灯灯光效果视频LED大灯效果.mp4 | 视频标题 |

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

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1010167 | 视频ID不能为空 |
| 1010164 | 视频文件名不能为空 |
| 1010304 | 修改视频标题当前仅支持本地上传视频 |
| 1140002 | 操作频繁，请等待3s后重试 |
| 2110042 | 视频记录查询异常 |
| 1010307 | 视频 ID 不存在 |
| 1010171 | 视频文件名不能大于 200 个字符 |

---

## open.item.video.count
**查询商家视频总数**

查询商家视频总数

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| videoType | Integer | 是 | 1 | 视频类型，1-本地上传视频 2-快手短视频 |
| aspectRatio | Integer | 否 | 1 | 视频比例，只在 videoType=1时传入有效。0-全部 1-1:1比例 2-4:3比例 3-9:16比例 4-16:9比例 6-4:3比例 |
| auditStatus | Integer | 否 | 2 | 审核状态，只在 videoType=1时传入有效。0-全部 1-审核中 2-审核通过 3-审核拒绝； |
| createTimeStart | Long | 否 | 1748217642000 | 视频上传时间范围（起始时间戳） |
| createTimeEnd | Long | 否 | 1748390442683 | 视频上传时间范围（结束时间戳） |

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
| data | VideoCountProto | 否 | {} | 视频总数信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1010179 | 视频类型非法 |
| 1010190 | 审核状态查询参数非法 |
| 1010191 | 视频比例查询参数非法 |
| 1010193 | 查询结束时间不能小于开始时间 |
| 2110042 | 视频记录查询异常 |
| 2110098 | 查询视频播放链接异常 |

---

## open.item.video.delete
**商家视频删除**

商家视频删除

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| videoType | Integer | 是 | 1 | 视频类型，1-本地上传视频 2-快手短视频。只在 videoType=1时传入有效。 |
| videoId | List<String> | 是 | ["15b789a67c05fb5a"] | 视频 ID |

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
| data | VideoDeleteResult | 否 | {} | 视频删除结果 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1010305 | 删除商家视频当前仅支持本地上传视频 |
| 1010306 | 一次最多删除50个视频 |
| 1010309 | 待删除视频为空 |
| 2110042 | 视频删除异常 |

---

## open.item.video.info
**查询商品视频详情**

查询商品视频详情

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| videoId | String | 是 | 15b789a67c05fb5a | 视频 ID |
| videoType | Integer | 是 | 1 | 视频类型，1-本地上传视频 2-快手短视频 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | VideoInfoProto | 否 | {} | 视频信息 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1010007 | 用户ID必须大于0 |
| 1010167 | 视频ID不能为空 |
| 1010179 | 视频类型非法 |
| 1010303 | 无权限查询其他用户视频 |
| 1240059 | 商品关联的短视频id不合法 |
| 2110042 | 查询视频上传记录异常 |

---

## open.item.video.list
**查询商家视频列表**

查询商家视频列表

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_item,merchant_item_basic`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| videoType | Integer | 是 | 1 | 视频类型，1-本地上传视频 2-快手短视频 |
| aspectRatio | Integer | 否 | 1 | 视频比例，只在 videoType=1时传入有效。0-全部 1-1:1比例 2-4:3比例 3-9:16比例 4-16:9比例 6-3:4比例 |
| auditStatus | Integer | 否 | 2 | 审核状态，只在 videoType=1时传入有效。0-全部 1-审核中 2-审核通过 3-审核拒绝； |
| createTimeStart | Long | 否 | 1748217642000 | 视频上传时间范围（起始时间戳） |
| createTimeEnd | Long | 否 | 1748390442683 | 视频上传时间范围（结束时间戳） |
| pageIndex | Integer | 是 | 1 | 查询页号 |
| pageSize | Integer | 是 | 10 | 一页查询数量（最多 50） |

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
| data | VideoListResult | 否 | {} | 视频列表数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1010179 | 视频类型非法 |
| 1010190 | 审核状态查询参数非法 |
| 1010191 | 视频比例查询参数非法 |
| 1010193 | 查询结束时间不能小于开始时间 |
| 1010187 | 视频列表查询页号不能小于0 |
| 1010188 | 视频列表查询数量不能小于0 |
| 1010189 | 视频列表一页查询数量不能超过50个 |
| 2110042 | 视频记录查询异常 |
| 2110098 | 查询视频播放链接异常 |

---
