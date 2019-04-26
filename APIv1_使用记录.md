# 使用记录

* [添加使用](#user-content-添加使用)
* [修改使用](#user-content-修改使用)
* [删除使用](#user-content-删除使用)
* [添加使用记录反馈](#user-content-添加使用记录反馈)

> 请及时更新文档 任何人发现文档和接口不符请及时通知团队维护者 

## 添加使用

通用添加使用接口

```
POST /record
```

### 参数

``` javascript
{
    "user": 1, // 使用者的gapper ID
    "user_name": "Doe John", // 使用者姓名
    "user_local": 1, // 使用者lims ID
    "equipment": "93724601f8c10f4953face21c4e9a472ef43cc46", // 仪器UUID
    "equipment_name": "仪器", // 仪器名称
    "start_time": "1539118802", // 使用记录开始时间
    "end_time": "1539118802", // 使用记录结束时间
    "status": 0, // 0=未反馈 1=正常 -1=故障
    "samples": 2, // 样品数
    "feedback": "反馈", // 反馈
    "yiqikong_id": 1, // 使用者的yiqikong ID
    "remarks": "备注", // 备注
}
```

### 响应

``` javascript
Status: 200 OK
-
null
```

## 修改使用

通用修改使用接口

```
PUT /record/:id // 利用yiqikong_id定位
```

### 参数

``` javascript
{
    "user": 1, // 使用者的gapper ID
    "user_name": "Doe John", // 使用者姓名
    "user_local": 1, // 使用者lims ID
    "equipment": "93724601f8c10f4953face21c4e9a472ef43cc46", // 仪器UUID
    "equipment_name": "仪器", // 仪器名称
    "start_time": "1539118802", // 使用记录开始时间
    "end_time": "1539118802", // 使用记录结束时间
    "status": 0, // 0=未反馈 1=正常 -1=故障
    "samples": 2, // 样品数
    "feedback": "反馈", // 反馈
    "yiqikong_id": 1, // 使用者的yiqikong ID
    "remarks": "备注", // 备注
}
```

### 响应

``` javascript
Status: 200 OK
-
null
```

## 删除使用

通用修改使用接口

```
DELETE /record/:id // 利用yiqikong_id定位
```

### 响应

``` javascript
Status: 200 OK
-
true
```

## 添加使用记录反馈

通用添加单个使用记录反馈接口

```
POST /feedback
```

### 参数

``` javascript
{
  "record": 1, // 仪器控使用记录id
  "status": 1, // 反馈状态 {0: 未反馈, 1: 正常, -1: 故障}
  "samples": 1, // 样品数
  "feedback": "备注信息", // 备注
}
```

### 响应

``` javascript
Status: 200 OK
-
{
  "id": 1, // 仪器控使用记录反馈id
  "yiqikong_id": 1, // 仪器控用户id
  "equipment": 1, // 仪器控仪器id
  "record": 1, // 仪器控使用记录id
  "status": 1, // 反馈状态 {0: 未反馈, 1: 正常, -1: 故障}
  "samples": 1, // 样品数
  "feedback": "备注信息", // 备注
}
```

``` javascript
Status: 400 Bad Request
```
