# 仪器状态

* [新增仪器状态](#user-content-新增仪器状态)
* [修改仪器状态](#user-content-修改仪器状态)

> 请及时更新文档 任何人发现文档和接口不符请及时通知团队维护者

## 新增仪器状态

通用新增仪器状态接口

```
POST /equipment/status
```

### 参数

``` javascript
{
  "id": 仪器状态ID
  "yiqikong_id": 这条状态记录对应yiqikong-directory的状态ID
  "equipment": "93724601f8c10f4953face21c4e9a472ef43cc46", // 仪器uuid
  "source_name": "swu", // 节点
  "source_id": 1, // 节点id
  "dtstart": "2018-10-11 14:23:12", // 仪器状态变更开始时间
  "dtend": "2018-10-11 14:23:12", // 仪器状态变更结束时间
  "status": 0, // 仪器状态(正常--0，暂时故障--1，报废--2)
  "description": 0, // 仪器状态变更描述
  "ctime": "2018-10-11 14:23:12", // 状态变更创建时间

}
```

### 响应

``` javascript
Status: 200 OK
-
{
  "equipment": "93724601f8c10f4953face21c4e9a472ef43cc46", // 仪器uuid
  "source_name": "swu", // 节点
  "source_id": 1, // 节点id
  "dtstart": "2018-10-11 14:23:12", // 仪器状态变更开始时间
  "dtend": "2018-10-11 14:23:12", // 仪器状态变更结束时间
  "status": 0, // 仪器状态(正常--0，暂时故障--1，报废--2)
  "description": 0, // 仪器状态变更描述
  "ctime": "2018-10-11 14:23:12", // 状态变更创建时间
}
```

``` javascript
Status: 400 Bad Request
```

## 修改仪器状态

通用修改仪器状态接口

```
PATCH /equipment/status
```

### 参数

``` javascript
{
  "dtstart": "2018-10-11 14:23:12", // 仪器状态变更开始时间
  "dtend": "2018-10-11 14:23:12", // 仪器状态变更结束时间
  "status": 0, // 仪器状态(正常--0，暂时故障--1，报废--2)
  "description": 0, // 仪器状态变更描述
}
```

### 响应

``` javascript
Status: 200 OK
-
{
  "id": 仪器状态ID
  "yiqikong_id": 这条状态记录对应yiqikong-directory的状态ID
  "equipment": "93724601f8c10f4953face21c4e9a472ef43cc46", // 仪器uuid
  "source_name": "swu", // 节点
  "source_id": 1, // 节点id
  "dtstart": "2018-10-11 14:23:12", // 仪器状态变更开始时间
  "dtend": "2018-10-11 14:23:12", // 仪器状态变更结束时间
  "status": 0, // 仪器状态(正常--0，暂时故障--1，报废--2)
  "description": 0, // 仪器状态变更描述
  "ctime": "2018-10-11 14:23:12", // 状态变更创建时间
}
```

``` javascript
Status: 404 Not Found
Status: 400 Bad Request
```

