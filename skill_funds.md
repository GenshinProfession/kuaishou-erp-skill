# 账单API

模块: `open.funds.*`
接口数量: 20

---

## open.funds.center.account.info
**查询现金户**

查询商家现金户状态和余额，渠道包括小店余额、微信、支付宝和安心钱包

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_funds`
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
| data | List<AccountInfoDto> | 否 | [] | 数据对象 |

---

## open.funds.center.get.daily.bill
**下载日账单（待下线）**

「待下线，请使用open.funds.financial.settled.bill.detail查询账单信息（新)」
下载商家日账单，首次请求会触发文件生成，需要轮询获取状态，状态为成功时才会生成下载地址;

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_funds`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| billDate | String | 否 | 20210901 | 账单日期， 格式：yyyyMMdd |
| billType | String | 否 | 1 | 账单类型， 1 货款日账单 2 小额打款日账单  3 履约日账单 4 商户已结算日账单下载 |
| expireDate | Long | 否 | 168 | 有效期，单位 小时 默认 168小时（ 保存7天 ）范围 24-720 文件过期后再申请会重新生成新文件 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | DailyBillDto | 否 | {} | 数据对象 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 100021 | 账单日期格式错误 |

---

## open.funds.center.get.depositinfo
**查询保证金余额**

查询商家保证金余额

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_funds`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| securityDepositType | Integer | 是 | 1 | 保证金类型 （自建保证金1，推广保证金2，跨境保证金7) |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | DepositInfoDto | 否 | {} | 保证金余额信息 |

---

## open.funds.center.get.withdraw.result
**查询现金户提现申请结果**

查询现金户提现申请结果（支持小店余额和安心钱包提现申请结果，微信和支付宝提现结果查询时暂不支持）

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_funds`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| withdrawNo | String | 是 | 1 | 业务提现号 |
| accountChannel | Integer | 是 | 4 | 提现渠道 （1 小店余额 2 微信 3 支付宝 4 安心钱包） |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | WithdrawRecordDto | 否 | {} | 数据对象 |

---

## open.funds.center.wirhdraw.record.list
**查询现金户提现列表**

查询商家现金户提现的记录列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_funds`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| limit | Integer | 否 | 10 | 页数限制 |
| createTimeStart | Long | 否 | 1631880218457 | 时间范围 |
| page | Integer | 否 | 1 | 页码 |
| accountChannel | Integer | 是 | 1 | 提现渠道 （1 小店余额 2 微信 3 支付宝 4 安心钱包） |
| createTimeEnd | Long | 否 | 1631880218457 | 时间范围 |
| subMerchantId | String | 是 | 20888 | 二级商户号 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | ListWithdrawRecordDto | 否 | {} | 数据对象 |

---

## open.funds.center.withdraw.apply
**申请现金户提现**

申请商家现金户提现（小店余额暂不支持提现）

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_funds`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| withdrawMoney | Long | 是 | 100 | 提现金额 |
| withdrawNo | String | 是 | 12345678 | 业务提现单号 |
| remark | String | 否 | 提现备注 | 提现备注  |
| accountChannel | Integer | 是 | 1 | 提现渠道 （1 小店余额 2 微信 3 支付宝 4 安心钱包） |
| subMerchantId | String | 是 | 2088888 | 二级商户号 （微信、支付宝，安心钱包 传入） |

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
| 100021 | 需要签约新的协议 |

---

## open.funds.financial.bill.batch.detail
**普通账单数据（待下线）**

待下线，请使用[open.funds.financial.settled.bill.detail(获取账单信息v2)@https://open.kwaixiaodian.com/zone/docs/api?name=open.funds.financial.settled.bill.detail&version=1]

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_funds`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| cursor | String | 否 | 50 | 游标 |
| settlementEndTime | Long | 是 | 1659283200000 | 商户的结算结束时间 |
| settlementStartTime | Long | 是 | 1660924800000 | 商户的结算开始时间 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 结果 |
| error_msg | String | 否 | success | 错误信息 |
| data | BatchQueryOrderBillDetailResponse | 否 | {} | 返回数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 6057009 | 账单查询异常 |

---

## open.funds.financial.bill.detail
**账单详情信息（待下线）**

待下线，请使用[open.funds.financial.settled.bill.detail(获取账单信息v2)@https://open.kwaixiaodian.com/zone/docs/api?name=open.funds.financial.settled.bill.detail&version=1]

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_funds`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| orderId | Long | 是 | 234123456 | 订单ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | OrderBillDetail | 否 | {} | 账单详情 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 6057007 | 订单不存在 |
| 6057009 | 账单查询异常 |

---

## open.funds.financial.bill.logistics.provider.query
**物流供应商账单明细**

物流供应商账单明细，只包括已结算账单

- 请求方式: `GET`
- 版本: 1
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| cursor | String | 否 | 12345435:124134 | 游标（首次查询不传，no_more表示无数据，不需要继续调用） |
| settlementTimeEnd | Long | 否 | 1742303140533 | 结算时间-结束（包含） |
| settlementTimeStart | Long | 否 | 1742301140000 | 结算时间-开始（包含），时间间隔不超过1天 |
| orderId | Long | 否 | 123434556 | 订单ID |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| result | Integer | 否 | 1 | 返回码，1表示成功 |
| cursor | String | 否 | 12345435:124135 | 游标（no_more表示无数据，不需要继续调用） |
| errorMsg | String | 否 | 错误信息 | 错误信息（若异常） |
| details | List<LogisticsProviderOrderBillDetail> | 否 | [] | 账单数据列表 |

---

## open.funds.financial.bill.post.sales.list
**查询超售后期账单列表**

查询超售后期账单列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_funds`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| cursor | String | 否 | 1 | 游标 |
| startTime | Long | 是 | 1659319567000 | 退款完成开始时间 |
| endTime | Long | 是 | 1659319567000 | 退款完成结束时间 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 状态码 |
| data | PcScrollGetRefundInvoiceListData | 否 | {} | 具体页面返回数据 |
| error_msg | String | 否 | success | 错误信息 |

---

## open.funds.financial.bill.query.account
**查询用户钱包账单（平安、聚力、支付宝、微信）**

查询用户钱包账单（平安、聚力、支付宝、微信），支持达人、商家

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_funds`
- 授权角色: 达人

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| cursor | String | 否 | "" | 游标 （第一页不传，从第二页开始写上一页的返回值，默认每页100条） |
| startTime | Long | 否 | 1711468800000 | 开始时间  左闭右开，最大时间范围为1天 |
| roleType | String | 否 | DISTRIBUTOR | 角色类型：达人DISTRIBUTOR、商家SELLER |
| bizType | List<String> | 否 | [] | 业务类型 （不传查全部）SETTLE (货款结算),WITHDRAW (余额提现),WITHDRAW_FAIL (余额提现失败),MARGIN_SETTLE (差额结算),SUBSIDY_RETURN (补差退回),SUBSIDY_RETURN_FAIL (补差退回失败),COMMISSION_RETURN (分账退回),REFUND (结算后退款),REFUND_FAIL (退款失败),FUND_FREEZE (资金冻结),FUND_UNFREEZE (资金解冻),FUND_TRANSFER (资金转账),FUND_TRANSFER_FAIL (资金转账失败),FUND_DEDUCT (资金扣减),FUND_DEDUCT_FAIL (资金扣减失败),FUND_DEDUCT_RETURN (资金扣减回退),FUND_UNFREEZE_DEDUCT (资金解冻并扣款),FUND_UNFREEZE_TEMPORARY (资金临时解冻),MARGIN_SETTLE（补结算),SUBSIDY_RETURN_FAIL（补贴扣除失败） |
| endTime | Long | 否 | 1711555200000 | 截止时间  左闭右开，最大时间范围为1天 |
| walletType | String | 否 | 5 | 钱包类型：5:安心钱包、18:聚力钱包、23:支付宝、24:微信 |
| subMchId | String | 否 | 12312311 | 商户号，非必填。安心钱包/聚力钱包可以不填，支付宝/微信账单必填 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| result | Integer | 否 | 1 | 结果码 |
| cursor | String | 否 | "" | 游标，no_more表示无下一页 |
| errorMsg | String | 否 | "" | 错误信息 |
| record | List<PinganBillDto> | 否 | [] | 账单列表 |

---

## open.funds.financial.freight.insurance.list
**查询运费险扣费明细**

查询商家运费险扣费明细

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_funds`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| cursor | String | 否 | 594521713130#1736901858455 | 游标，上一次请求的cursor值，首次查询无需传值 |
| startCompleteTime | Long | 是 | 1659283200000 | 扣款成功开始时间 |
| endCompleteTime | Long | 是 | 1661875200000 | 扣款成功结束时间 |
| accountType | String | 否 | SHIPPING_INSURANCE | 账号类型, 不填默认查SHIPPING_INSURANCE_HISTORY， 先查退货补运费（升级前），后查退货补运费（升级后）   SHIPPING_INSURANCE_HISTORY：退货补运费（升级前）   SHIPPING_INSURANCE：退货补运费（升级后） |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| data | FreightInsuranceDetailResponse | 否 | {} | 运费险扣费明细查询 |
| err_msg | String | 否 | 异常 | 如果错误返回文案 |

---

## open.funds.financial.pingan.bill
**查询安心钱包账务明细**

查询安心钱包账务明细
商家如果开通安心钱包，后续货款结算都会到安心钱包。
查询安心钱包账务明细包含货款结算，还有余额提现，补结算等场景。

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_funds`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| cursor | String | 否 | S12345678 | 游标 （第一页不传，从第二页开始填写上一页的返回值，默认每页20条） |
| startTime | Long | 是 | 1671604769003 | 账务日期开始 （仅支持过去6个月内的日期查询） |
| endTime | Long | 是 | 1671604769003 | 账务日期截止（最早只能查到上一日数据） |
| bizType | List<String> | 否 | ["SETTLE"] | 业务类型 （不传查全部） FUND_UNFREEZE_TEMPORARY(扣减前临时解冻) COMMISSION_RETURN_DEDUCT(佣金返还) SETTLE(货款结算) WITHDRAW(余额提现) WITHDRAW_FAIL(提现失败) MARGIN_SETTLE(补结算) SUBSIDY_RETURN(补贴扣除) SUBSIDY_RETURN_FAIL(补贴扣除失败) COMMISSION_RETURN(佣金/技术服务费返还) REFUND(结算后退款) REFUND_FAIL(结算后退款失败) FUND_FREEZE(资金冻结) FUND_UNFREEZE(资金解冻) FUND_TRANSFER(资金转账) FUND_TRANSFER_FAIL(资金转账失败) FUND_DEDUCT(资金扣减) FUND_DEDUCT_FAIL(资金扣减失败) FUND_DEDUCT_RETURN(资金扣减回退) COMMON_REWARD(资金转入) COMMON_FUND_TAKE_BACK(资金转入回退) COMMON_WITHDRAW(余额提现) |
| subMchId | String | 否 | 5121121212121 | 安心钱包ID （可不填写，默认查询当前生效中的安心钱包。若无数据，请检查安心钱包是否已经变更，请传入旧的安心钱包id再进行查询） |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | QueryPinganBillListResponse | 否 | {} | 数据 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1001 | 时间范围错误 |
| 6000001 | 当前操作过于频繁，请稍后重试 |

---

## open.funds.financial.query.bill.list
**查询达人账单列表**

导出场景，根据账单类型查询账单列表。

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_funds`
- 授权角色: 达人

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| endTime | Long | 否 | 1646236800000 | 截止时间  左闭右闭区间，最大时间范围小于1天 |
| scrollId | String | 否 | "" | 游标 |
| orderStatus | Integer | 否 | 0 | 订单状态：0全部，30待发货，40已发货，50已签收，70交易完成 |
| startTime | Long | 否 | 1646150400002 | 开始时间  左闭右闭区间，最大时间范围小于1天 |
| billType | String | 否 | 6 | 账单类型：6：达人未结算账单，7：达人已结算账单 |
| accountChannel | List<String> | 否 | [] | 渠道类型：微信：WECHAT，支付宝：ALIPAY_ZFT，平安：PINGAN_JZB |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| total | Long | 否 | 2 | 总数 |
| errorMsg | String | 否 | "" | 错误日志 |
| distributorSettledOrderData | DistributorSettledOrderBillListDTO | 否 | {} | 达人已结算账单数据列表 |
| scrollId | String | 否 | "no_more" | 游标，no_more表示无下一页 |
| distributorUnSettledOrderData | DistributorUnSettledOrderBillListDTO | 否 | {} | 达人未结算账单数据列表 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 1000002 | 参数错误 |

---

## open.funds.financial.settled.bill.detail
**查询账单信息（新）**

查询商家账单信息，支持基于order_id的单个查询和基于结算时间的批量订单查询

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_funds`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| cursor | String | 否 | 1692066064000:2122500000002353 | 游标，第一个数字表示订单创建时间，第二个数字表示订单号 |
| settlementStartTime | Long | 否 | 1659283200000 | 结算开始时间，根据时间范围批量查询时与账单完成时间必填一个 |
| settlementEndTime | Long | 否 | 1659283200000 | 结算结束时间，根据时间范围批量查询时与账单完成时间必填一个 |
| orderId | Long | 否 | 2122500000002352 | 订单号，根据订单号查询时必填 |
| size | Integer | 否 | 10 | 分页尺寸，默认为10 |
| orderCompleteStartTime | Long | 否 | 1659283200000 | 账单完成时间开始，根据时间范围批量查询时，与结算时间必填一个 |
| orderCompleteEndTime | Long | 否 | 1659283200000 | 账单完成时间结束，根据时间范围批量查询时，与结算时间必填一个 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | OpenApiQueryOrderBillDetailResponse | 否 | {} | 返回数据 |

---

## open.funds.financial.statement.list
**查询货款账单明细**

查询商家货款账单明细 (只有安心钱包渠道)
查询货款账单明细只有货款结算的账单
在安心钱包账单的基础上，扩展了一些账单计费项的数据。

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_funds`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| cursor | String | 否 | S123456789 | 游标 （第一页不传，从第二页开始填写上一页的返回值，默认每页20条） |
| startTime | Long | 是 | 1671604769003 | 账务日期开始 （仅支持过去6个月内的日期查询） |
| endTime | Long | 是 | 1671604769003 | 账务日期截止（最早只能查到上一日数据） |
| subMchId | String | 否 | 51212121212121 | 安心钱包ID （可不填写，默认查询当前生效中的安心钱包） |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | QueryBillStatementListResponse | 否 | {} | 数据 |

---

## open.funds.platform.center.agreement.bill.download
**辛选年框账单下载**

辛选年框账单下载，仅用于获取下载链接

- 请求方式: `GET`
- 版本: 1
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| date | Integer | 是 | 20241001 | 指定的下载日期，yyyyMMdd格式 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| downloadUrl | String | 否 | https://xxxx | 对应日期的日账单下载链接 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |

---

## open.funds.subsidy.audit.invoice.info
**国补消费者发票信息查询接口**

国补消费者发票信息查询接口

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_funds`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| oid | String | 是 | 202502110040228 | 快手订单号 |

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
| data | OpenInvoiceInfo | 否 | {} | 国补消费者开票信息 |

---

## open.funds.subsidy.open.apply.invoice
**国补审计提交发票**

国补审计提交发票

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_funds`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| amount | Long | 否 | 1 | 开票金额（不传，系统自动计算） |
| relateOrderNo | String | 是 | 43536346536 | 同快手电商开放平台-快手电商官网 里的oid |
| invoiceType | Integer | 是 | 1 | 发票形式（电子），固定传1 |
| invoiceOpenKind | Integer | 是 | 1 | 发票类型：增值税普票传1，数电普票传3 |
| electronInvoiceInfoList | List<InvoiceDetailInfoProto> | 是 | [] | 发票列表（只能传1张发票信息） |
| taxRate | String | 是 | 434 | 如13%税率，传13即可 |
| token | String | 否 | token | token（不填） |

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

---

## open.funds.subsidy.open.apply.invoice.file
**国补审计提交发票附带文件**

国补审计提交发票附带文件
调用方式见：https://docs.qingque.cn/d/home/eZQBHsmmNHWDQ2VF6_zr4Zjzo?identityId=1zcQPfssrKt

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_funds`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| relateOrderNo | String | 是 | 43536346536 | 同快手电商开放平台-快手电商官网 里的oid |
| invoiceOpenKind | Integer | 是 | 1 | 发票类型：增值税普票传1，数电普票传3 |
| taxRate | String | 是 | 434 | 如13%税率，传13即可 |
| certNo | String | 是 | 914535346242CDE | 销售方纳税人识别号，如果是供销模式，传供应商纳税人识别号 |
| invoiceName | String | 是 | 订单A的发票.pdf | 发票文件原始名称；其中广东非广州地区、郑州、武汉发票文件名称必须以.pdf、.png或者.jpg结尾 |
| invoiceOpenDate | Long | 是 | 1735660800000 | 发票开具日期 |
| invoiceBytes | Bytes | 是 | 二进制文件内容 | 发票文件二进制信息。Content-Type必须使用multipart/form-data;charset=utf-8传入数据，此字段为参数顶层，按照图片字节数组（不是base64）方式传入。可以点击上传商品图片接口请求示例查看 |
| count | Integer | 是 | 2 | 数量 |
| goods | String | 是 | 35436RFEET4D | 货物或应税劳务服务名称（含型号） |
| invoiceCode | String | 否 | 3525436 | 发票代码；增值税普票必传 |
| invoiceVerifyCode | String | 否 | 3435 | 发票校验码；增值税普票必传 |
| invoiceTax | String | 是 | 33 | 发票税额（单位元） |
| taxAuthorityCode | String | 否 | 3442543 | 参加江苏省国补的订单必填 税务机构代码查询指引： 1. 电子税务局查询：      登录“国家税务总局电子税务局”官网，进入“我要查询”-“税务机关信息”。   2. 电话咨询：      拨打12366纳税服务热线，提供所在地区名称获取代码。   3. 实地查询：      前往当地税务局办事大厅，通过窗口或自助终端查询。 |
| invoiceLocationCode | String | 否 | 110101 | 参加江苏省国补的订单必填，填区级对应的6位行政区划代码https://www.mca.gov.cn/mzsj/xzqh/2023/202301xzqh.html 如：江苏省-南京市-玄武区，填320102 |
| excludeTaxAmount | String | 是 | 45 | 发票不含税金额（单位元） |
| isvCode | String | 是 | test | 快手分配业务code，对接时需要找快手分配 |
| invoiceNo | String | 是 | 345324324 | 发票号码 |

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
