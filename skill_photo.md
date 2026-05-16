# 短视频API

模块: `open.photo.*`
接口数量: 6

---

## open.photo.count
**查询视频数量**

查询视频数量（商家子账号不能调用该接口）

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_video`
- 授权角色: 用户

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Long | 否 | 1 | 状态码，1表示成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | PhotoCountData | 否 | {} | 数据 |

---

## open.photo.delete
**删除视频**

删除视频（商家子账号不能调用该接口）

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_video`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| photoId | String | 否 | 3x2ii2t4tw9vxe6 | 视频Id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | success | 错误信息 |

---

## open.photo.info
**查询单一视频详情**

查询单一视频详情（商家子账号不能调用该接口）

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_video`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| photoId | String | 是 | fdadfad | 作品id |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | success | 返回错误信息 |
| data | VideoInfo | 否 | {} | 视频信息 |

---

## open.photo.list
**查询用户视频列表**

查询用户视频列表（商家子账号不能调用该接口）

- 请求方式: `GET`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_video`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| cursor | String | 否 | 1 | 游标，用于分页，值为作品id。分页查询时，传上一页create_time最小的photo_id。第一页不传此参数。 |
| count | Integer | 否 | 1 | 数量，默认为20,最大不超过200 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | success | 错误信息 |
| data | GetPhotoListData | 否 | {} | 返回数据 |

---

## open.photo.publish
**发布视频**

发布视频（商家子账号不能调用该接口）
1.流程为：使用创建视频API创建视频-上传视频-使用发布视频API发布视频，流程可查看[短视频解决方案@https://open.kwaixiaodian.com/solution/detail?pageSign=be565dfc5ca82ebb4683bc208f7929051660285441694]
2.发布视频API详情示例可查看“[短视频-发布视频示例@https://www.postman.com/cloudy-robot-181086/workspace/openkwaixiaodian/request/23027995-7a1a6793-2bc8-4c78-bef7-1a4f6dbbbac6]“，注意Content-Type和body体参数

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_video`
- 授权角色: 用户

### 请求参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| uploadToken | String | 是 | fdafdafdsa | 用户唯一标识 |

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码，1成功 |
| error_msg | String | 否 | success | 错误信息 |
| data | VideoInfo | 否 | {} | 视频信息 |

---

## open.photo.start.upload
**创建视频**

创建视频（商家子账号不能调用该接口）
1.流程为：使用创建视频API创建视频-上传视频-使用发布视频API发布视频，流程可查看[短视频解决方案@https://open.kwaixiaodian.com/solution/detail?pageSign=be565dfc5ca82ebb4683bc208f7929051660285441694]
2.创建视频API详情示例可查看“[短视频-创建视频示例@https://www.postman.com/cloudy-robot-181086/workspace/openkwaixiaodian/request/23027995-a0be2281-369e-41cf-b7a4-9e06bde281cc]”

- 请求方式: `POST`
- 版本: 1
- 需要授权: 是
- 权限范围: `merchant_video`
- 授权角色: 用户

### 响应参数

| 参数名 | 类型 | 必填 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| code | String | 否 | 1 | 主返回码 |
| msg | String | 否 | success | 主返回信息 |
| sub_code | String | 否 | 1 | 子返回码 |
| sub_msg | String | 否 | success | 子返回信息 |
| result | Integer | 否 | 1 | 返回码 |
| error_msg | String | 否 | success | 错误信息 |
| data | StartUploadResutData | 否 | {} | 返回数据 |

---
