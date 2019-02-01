# 会议室预约信息

* [获取会议室的单个预约信息](#meeting-reserve-获取单个预约)
* [获取会议室的多个预约信息](#meeting-reserve-获取多个预约)
* [添加会议室的预约信息](#meeting-reserve-添加预约)
* [修改会议室的预约信息](#meeting-reserve-修改预约)
* [删除会议室的预约信息](#meeting-reserve-删除预约)

> 请及时更新文档 任何人发现文档和接口不符请及时通知团队维护者

## 获取会议室的单个预约信息

通用获取会议室的单个预约接口

```
GET /reserve/:id
```

### 响应

``` javascript
Status: 200 OK
-
{
  "id": 1, // 预约ID
  "meeting_id": 1, // 预约的会议室的ID
  "user_id": 1, // 预约者ID
  "type": "all / part", // 参与者类型(all: 全部成员, part: 部分成员)
  "roles": "", // 暂无
  "groups": "", // 暂无
  "users": "{"1":"Doe John (大得创同实验室管理系统)"}", // 参与者(JSON形式, key为人员ID, value为人员姓名 + (课题组名称))
  "dtstart": "2019-02-01 09:00:00", // 预约起始时间
  "dtend": "2019-02-01 10:00:00", // 预约结束状态
  "description": "备注" // 备注
  "ctime": "2019-01-01 09:00:00", // 创建时间
  "mtime": "2019-01-01 09:00:00", // 修改时间
}
```

``` javascript
Status: 404 Not Found
-
"没有找到对应的送样信息"
```

## 获取会议室的多个预约信息

通用获取会议室的多个预约接口

```
GET /reserve
```

### 参数

``` javascript
{
  "meeting_id": 1, // 预约的会议室的ID
  "user_id": 1, // 预约者ID
  "dtstart": "2019-02-02 09:00:00", // 预约起始时间
  "dtend": "2019-02-02 09:00:00", // 预约结束状态

}
```

### 响应

``` javascript
Status: 200 OK
-
{}
  "total": 100,
  "data": [
    {
        "id": 1, // 预约ID
        "meeting_id": 1, // 预约的会议室的ID
        "user_id": 1, // 预约者ID
        "type": "all / part", // 参与者类型(all: 全部成员, part: 部分成员)
        "roles": "", // 暂无
        "groups": "", // 暂无
        "users": "{"1":"Doe John (大得创同实验室管理系统)"}", // 参与者(JSON形式, key为人员ID, value为人员姓名 + (课题组名称))
        "dtstart": "2019-02-01 09:00:00", // 预约起始时间
        "dtend": "2019-02-01 10:00:00", // 预约结束状态
        "description": "备注" // 备注
        "ctime": "2019-01-01 09:00:00", // 创建时间
        "mtime": "2019-01-01 09:00:00", // 修改时间
    },
    ...
  ]
}
```

## 添加会议室的预约信息

通用添加会议室预约接口

```
POST /reserve
```

### 参数

``` javascript
{
  "meeting_id": 1, // 预约的会议室的ID
  "name": "会议室预约", // 会议室预约的主题
  "user_id": 1, // 预约者ID
  "type": "all / part", // 参与者类型(all: 全部成员, part: 部分成员)  
  "dtstart": "2019-02-02 09:00:00", // 预约起始时间
  "dtend": "2019-02-02 09:00:00", // 预约结束状态
  "users": "{"1":"Doe John (大得创同实验室管理系统)"}", // 参与者(JSON形式, key为人员ID, value为人员姓名 + (课题组名称))
  "description": "备注" // 备注
}
```

### 响应

``` javascript
Status: 200 OK
-
{
  "id": 1, // 预约ID
  "meeting_id": 1, // 预约的会议室的ID
  "user_id": 1, // 预约者ID
  "type": "all / part", // 参与者类型(all: 全部成员, part: 部分成员)
  "roles": "", // 暂无
  "groups": "", // 暂无
  "users": "{"1":"Doe John (大得创同实验室管理系统)"}", // 参与者(JSON形式, key为人员ID, value为人员姓名 + (课题组名称))
  "dtstart": "2019-02-01 09:00:00", // 预约起始时间
  "dtend": "2019-02-01 10:00:00", // 预约结束状态
  "description": "备注" // 备注
  "ctime": "2019-01-01 09:00:00", // 创建时间
  "mtime": "2019-01-01 09:00:00", // 修改时间
}
```

``` javascript
Status: 400 Bad Request
-
"参数错误"
```

``` javascript
Status: 500 Server Error
-
"服务器异常"
```

## 修改会议室的预约信息

通用修改会议室预约接口

```
PUT /reserve/:id
```

### 参数

``` javascript
{
  "name": "会议室预约", // 会议室预约的主题
  "user_id": 1, // 预约者ID
  "type": "all / part", // 参与者类型(all: 全部成员, part: 部分成员)
  "users": "{"1":"Doe John (大得创同实验室管理系统)"}", // 参与者(JSON形式, key为人员ID, value为人员姓名 + (课题组名称))
  "dtstart": "2019-02-02 09:00:00", // 预约起始时间
  "dtend": "2019-02-02 09:00:00", // 预约结束状态
  "description": "备注" // 备注
}
```

### 响应

``` javascript
Status: 200 OK
-
{
  "id": 1, // 预约ID
  "meeting_id": 1, // 预约的会议室的ID
  "user_id": 1, // 预约者ID
  "type": "all / part", // 参与者类型(all: 全部成员, part: 部分成员)
  "roles": "", // 暂无
  "groups": "", // 暂无
  "users": "{"1":"Doe John (大得创同实验室管理系统)"}", // 参与者(JSON形式, key为人员ID, value为人员姓名 + (课题组名称))
  "dtstart": "2019-02-01 09:00:00", // 预约起始时间
  "dtend": "2019-02-01 10:00:00", // 预约结束状态
  "description": "备注" // 备注
  "ctime": "2019-01-01 09:00:00", // 创建时间
  "mtime": "2019-01-01 09:00:00", // 修改时间
}
```

``` javascript
Status: 400 Bad Request
-
"参数错误"
```

``` javascript
Status: 404 Not Found
-
"没有找到对应的送样信息"
```

``` javascript
Status: 500 Server Error
-
"服务器异常"
```

## 删除会议室的预约信息

通用删除会议室预约接口

```
DELETE /reserve/:id
```

### 响应

``` javascript
Status: 200 OK
-
true
```

``` javascript
Status: 404 Not Found
-
"没有找到对应的送样信息"
```

``` javascript
Status: 500 Server Error
-
"服务器异常"
```