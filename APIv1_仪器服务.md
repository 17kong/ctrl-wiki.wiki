# 用户信息

* [获取单个仪器](#user-content-获取单个仪器)
* [部分修改仪器](#user-content-部分修改仪器)

> 请及时更新文档 任何人发现文档和接口不符请及时通知团队维护者 

## 获取单个仪器

通用获取单个仪器接口

```
GET /equipment/:uuid
```

### 响应

``` javascript
Status: 200 OK
-
{
  "source_name": "swu", // 来源LAB
  "source_id": 1, // 来源ID
  "uuid": "93724601f8c10f4953face21c4e9a472ef43cc46", // 仪器UUID
  "device_id": "epc://93724601f8c10f49=", // 仪器的控制器ID
  "private_url": "http://10.0.10.1", // 仪器所属节点的地址
  "name": "电子显微镜", // 仪器名称
  "can_reserv": 1, // 接受预约
  "can_sample": 0, // 接受送样
  "sample_lock": 1, // 是否锁定仪器负责人对该仪器的送样设置
  "reserv_lock": 1, // 是否锁定仪器负责人对该仪器的预约设置
  "need_approval": 1, // 是否审核方可使用
  "need_training": 0, // 是否培训方可使用
}
```

``` javascript
Status: 404 Not Found
-
"没有找到对应的仪器信息"
```

## 部分修改仪器

通用部分修改仪器信息接口

```
PATCH /equipment/:uuid
```

### 参数

``` javascript
{
  "can_reserv": 1, // 接受预约
  "can_sample": 0, // 接受送样
  "need_approval": 1, // 是否审核方可使用
  "need_training": 0, // 是否培训方可使用
  "sample_lock": 1, // 是否锁定仪器负责人对该仪器的送样设置
  "reserv_lock": 1, // 是否锁定仪器负责人对该仪器的预约设置
}
```

### 响应

``` javascript
Status: 200 OK
-
{
  "source_name": "swu", // 来源LAB
  "source_id": 1, // 来源ID
  "uuid": "93724601f8c10f4953face21c4e9a472ef43cc46", // 仪器UUID
  "device_id": "epc://93724601f8c10f49=", // 仪器的控制器ID
  "private_url": "http://10.0.10.1", // 仪器所属节点的地址
  "name": "电子显微镜", // 仪器名称
  "can_reserv": 1, // 接受预约
  "can_sample": 0, // 接受送样
  "sample_lock": 1, // 是否锁定仪器负责人对该仪器的送样设置
  "reserv_lock": 1, // 是否锁定仪器负责人对该仪器的预约设置
  "need_approval": 1, // 是否审核方可使用
  "need_training": 0, // 是否培训方可使用
}
```

``` javascript
Status: 404 Not Found
-
"没有找到对应的仪器信息"
```

``` javascript
Status: 500 Server Error
-
"服务器异常"
```
