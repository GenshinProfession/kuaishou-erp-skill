# 评价API

模块: `open.comment.*`
接口数量: 3

---

## open.comment.add
**回复评价**

商家回复订单的评价，当前支持文字回复
1.商家在买家评价后30天内允许回复评价，请注意追加评价前注意时间
2.商家不允许修改评价
3.商家回复评价仅支持回复首次的评价
4.“确认收货“且未评价的订单也支持评价
5.买家评价后的180天允许买家追加评价

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_comment`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| outInfo | ItemCommentOutInfo | 是 | {} | 业务参数 |
| replyToCommentId | Long | 是 | 3086863979 | 回复的评论id |
| content | String | 是 | "这是一个回复“ | 评价内容 |
| option | CreateOption | 是 | {} | 1 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 返回码描述 |
| data | CommentData | 否 | {} | 1 |

### 错误码

| 错误码 | 描述 |
| --- | --- |
| 2 | 操作过于频繁，请稍后再试 |
| 21 | 回复时间无效 |
| 3608 | 无权操作 |

---

## open.comment.list.get
**查询评价列表**

查询当前商家的评价列表

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_comment`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| outOrderNo | String | 否 | 2040400016317056 | 订单id |
| serviceScore | List<Integer> | 否 | [2] | 服务评分 |
| qualityScore | List<Integer> | 否 | [5] | 质量评分 |
| logisticsScore | List<Integer> | 否 | [4] | 物流评分 |
| offset | Integer | 是 | 2 | 偏移量.  页数*limit |
| limit | Integer | 是 | 10 | 每页返回最大数目，最大20 |
| createTimeFrom | Long | 否 | 1605234213381 | 评论创建时间from |
| createTimeTo | Long | 否 | 1605234215581 | 评论创建时间to |
| classifyType | Integer | 否 | 1 | 分类类型  UNKNOWN_CLASSIFY_TYPE = 0; // 全部 REPLIED_CLASSIFY = 1; // 已回复 NO_REPLIED_CLASSIFY = 2; // 未回复 ATTACHED_CLASSIFY = 3; // 有追评 COMPLAIN_CLASSIFY = 4; // 已投诉 |
| outItemId | Long | 否 | 388565022056 | 商品id |
| itemTitle | String | 否 | 印花T恤 | 商品名称 |
| rootCommentTag | List<Integer> | 否 | [] | 主评论的标签 |
| complainStatus | Integer | 否 | 1 | 评论申诉状态  NO_COMPLAIN_YET = 0; // 暂无投诉 AUDITING_COMPLAIN = 1; // 投诉审核中 THROUGH_COMPLAIN = 2; // 投诉审核通过 REJECT_COMPLAIN = 3; // 投诉审核拒绝 MODIFY_COMPLAIN = 4; // 审核驳回待修改 UNKNOWN_COMPLAIN_STATUS = 5; // 全部 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 返回码描述 |
| data | CommentDataRes | 否 | {} | 返回数据 |

---

## open.subcomment.list.get
**查询自评价**

根据主评价查询子评价详情

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_comment`
- 授权角色: 商家

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| rootCommentId | Long | 是 | 2510222635 | 主评价id |
| itemSkuId | Long | 是 | 399565023056 | 商品skuId |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | SUCCESS | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | SUCCESS | 返回码描述 |
| data | List<SubCommentInfo> | 否 | [] | 子评 |

---
