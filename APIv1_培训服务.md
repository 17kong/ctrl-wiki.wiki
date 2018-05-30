# 用户信息

* [获取单个培训记录](#user-content-获取单个培训记录)
* [添加培训记录](#user-content-添加培训记录)
* [修改培训记录](#user-content-修改培训记录)

> 请及时更新文档 任何人发现文档和接口不符请及时通知团队维护者 

## 获取单个培训记录

通用获取单个培训记录接口

```
GET /equipment/training/:id
```

### 响应

``` javascript
Status: 200 OK
-
{
  "equipment": "93724601f8c10f4953face21c4e9a472ef43cc46", // 仪器UUID
  "user": 1, // 用户yiqikong_id
  "user_name": 'Doe John', // 用户姓名
  "user_local": 1, // 用户本地id
  "status": 1, // 培训状态
  "source_name": "swu", // 来源LAB
  "source_id": 1, // 来源ID
  "atime": "2019-01-01", // 过期时间
  "ctime": "2018-01-01", // 创建时间
}
```

``` javascript
Status: 404 Not Found
-
"没有找到对应的培训信息"
```

## 添加培训记录

通用添加培训记录接口

```
POST /equipment/training
```

### 参数

``` javascript
{
  "user": 1, // 用户yiqikong_id
  "user_name": 'Doe John', // 用户姓名
  "user_local": 1, // 用户本地id
  "equipment": "93724601f8c10f4953face21c4e9a472ef43cc46", // 仪器UUID
  "status": 1, // 培训状态
  "source_name": "swu", // 来源LAB
  "source_id": 1, // 来源ID
  "atime": "2019-01-01", // 过期时间
}
```

### 响应

``` javascript
Status: 200 OK
-
{
  "equipment": "93724601f8c10f4953face21c4e9a472ef43cc46", // 仪器UUID
  "user": 1, // 用户yiqikong_id
  "user_name": 'Doe John', // 用户姓名
  "user_local": 1, // 用户本地id
  "status": 1, // 培训状态
  "source_name": "swu", // 来源LAB
  "source_id": 1, // 来源ID
  "atime": "2019-01-01", // 过期时间
  "ctime": "2018-01-01", // 创建时间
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

## 修改培训记录

通用修改培训记录接口

```
PUT /equipment/training/:id // 利用ctrl id定位
PUT /equipment/training {"source_name": "swu", "source_id": 1} // 利用source定位
```

### 参数

``` javascript
{
  "status": 1, // 培训状态
  "atime": "2019-01-01", // 过期时间
}
```

### 响应

``` javascript
Status: 200 OK
-
{
  "equipment": "93724601f8c10f4953face21c4e9a472ef43cc46", // 仪器UUID
  "user": 1, // 用户yiqikong_id
  "user_name": 'Doe John', // 用户姓名
  "user_local": 1, // 用户本地id
  "status": 1, // 培训状态
  "source_name": "swu", // 来源LAB
  "source_id": 1, // 来源ID
  "atime": "2019-01-01", // 过期时间
  "ctime": "2018-01-01", // 创建时间
}
```

``` javascript
Status: 404 Not Found
-
"没有找到对应的培训记录"
```

``` javascript
Status: 500 Server Error
-
"服务器异常"
```
