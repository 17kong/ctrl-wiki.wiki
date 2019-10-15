# App 部署

### 0. 将 Lims2 升级到 2.18及以上

### 1. 创建 Swoole Docker

>创建完 Docker 之后，需要进入其并更新 Gini 框架

```
docker run \
    --name swoole \
    -d \
    -p 172.17.42.1:4001:4001 \
    -p 172.17.42.1:4002:4002 \
    -p 172.17.42.1:4003:4003 \
    -p 172.17.42.1:4004:4004 \
    -p 172.17.42.1:4005:4005 \
    -p 172.17.42.1:4006:4006 \
    -p 172.17.42.1:4007:4007 \
    -p 172.17.42.1:4008:4008 \
    -p 172.17.42.1:4009:4009 \
    -p 172.17.42.1:4010:4010 \
    -p 172.17.42.1:4011:4011 \
    -p 172.17.42.1:4012:4012 \
    -p 172.17.42.1:4013:4013 \
    -p 172.17.42.1:4014:4014 \
    -p 172.17.42.1:4015:4015 \
    -v /data/gini-modules:/data/gini-modules \
    --restart=always \
    huangstomach/gini-swoole:0.9.1
```

### 2. 重新建立 Beanstalkd 的 Docker

>重新建立 Beanstalkd 的 Docker 的目的是将其对公网开放，以便让 17Kong 能访问到

```
docker stop beanstalkd

docker rm -f beanstalkd

sudo rm -rf /home/genee/beanstalkd/data/*

docker run \
    --name beanstalkd \
    -d \
    -v /home/genee/beanstalkd/data:/data \
    --restart=always \
    -p 11300:11300 \
    docker.genee.in/genee/beanstalkd:v1.10.0-d2017112401
```

### 3. 打开 Lims2 相关模块

>打开 Lims2 的 app 和 yiqikong_approval 模块(修改站点下的 lab.php 文件)，并执行create\_orm\_table

### 4. 更新 reserv-server

>使用大于 0.5.0 版本的 Docker Image 创建新的 reserv-server 容器(注意新版本配置文件的区别)

```
docker rm -f reserv-server

docker run \
    --name=reserv-server \
    -d \
    -v /home/genee/reserv-server/config:/usr/src/app/config \
    -v /home/genee/reserv-server/logs:/usr/src/app/logs \
    -p 172.17.42.1:9898:9898 \
    -p 172.17.42.1:9509:9509 \
    --restart=always \
    docker.genee.in/genee/reserv-server:v0.7.2-d2019011101
```

### 5. 安装 App 相关的 Gini 应用

* 需要安装如下应用 (先建立同名数据库)
  * ctrl-charge
  * ctrl-equipment
  * ctrl-record
  * ctrl-reserve 请使用 0.1.8 版本
  * ctrl-sample
  * ctrl-user

**请务必进行框架更新！！！**

```
gini composer init
composer install
gini cache
gini orm update
```

### 6. 修改 ctrl 配置

> 修改所有ctrl服务的 raw/config/app.yml 配置。如下配置，将 rpc 块下的第一行 LAB\_ID 修改为对应站点的 LAB\_ID

```
rpc:
  geneegroup:
    url: http://172.17.42.1/lims/api
    client_id: 5a298e93-158d-4e22-83cf-6ceb62e9b4f1
    client_secret: 2c8ec39e-9887-482a-b28b-e64c496b601c
```

> 修改ctrl-reserve 服务中的raw/config/app.yml 配置。将site块下增加自身LAB\_ID的配置，如下所示：
```
siteid:
  ayfy_repro: 'cf-lite'
```

> 其中ctrl-equipment服务在更新完配置后需要强制更新一次全量仪器信息

```
gini equipment get
```

### 7. 增加 supervisor 配置

>以软连接的方式增加 supervisor 配置，配置均来源于代码库，最后需要重启步骤1创建的的 Swoole Docker

```
ln -s /data/gini-modules/ctrl-charge/supervisor.ctrl.charge.conf .
ln -s /data/gini-modules/ctrl-charge/supervisor.ctrl.charge.mq.conf .
ln -s /data/gini-modules/ctrl-equipment/supervisor.ctrl.equipment.conf .
ln -s /data/gini-modules/ctrl-equipment/supervisor.ctrl.equipment.mq.conf .
ln -s /data/gini-modules/ctrl-record/supervisor.ctrl.record.conf .
ln -s /data/gini-modules/ctrl-record/supervisor.ctrl.record.mq.conf .
ln -s /data/gini-modules/ctrl-reserve/supervisor.ctrl.reserve.conf .
ln -s /data/gini-modules/ctrl-reserve/supervisor.ctrl.reserve.mq.conf .
ln -s /data/gini-modules/ctrl-sample/supervisor.ctrl.sample.conf .
ln -s /data/gini-modules/ctrl-sample/supervisor.ctrl.sample.mq.conf .
ln -s /data/gini-modules/ctrl-user/supervisor.ctrl.user.mq.conf .
```

```
docker restart swoole
```

### 8. 增加 ctrl-equipment 的 cron 配置

>确定 cron-server 的版本大于等于 v1.2.0-d2018032801，在其配置文件 sites 块中增加如下配置并重启：

```
{
  name: 'ctrl-equipment',
  type: 'gini',
  api_url: 'http://172.17.42.1/ctrl-equipment/api',
}
```

```
docker restart cron-server
```

### 9. 安装 Jarvis

>在用户目录下增加 Javirs 映射文件夹(config & logs，具体可参考青岛大学)

```
docker pull docker.genee.in/genee/jarvis:v0.3.0-d2018112103

docker run \
    -d \
    --name=jarvis \
    -v /home/genee/jarvis/config:/usr/src/app/config \
    -v /home/genee/jarvis/logs:/usr/src/app/logs \
    -p 172.17.42.1:2099:2099 \
    --restart=always \
    docker.genee.in/genee/jarvis:v0.3.0-d2018112103

```

### 10. 增加 Nginx 配置

>直接在站点现有 Nginx 配置上增加如下配置并重启 Nginx Docker 即可

```
location /ctrl-equipment {
    proxy_http_version 1.1;
    proxy_redirect off;
    proxy_set_header Connection "keep-alive";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    if (!-e $request_filename) {
        proxy_pass http://172.17.42.1:4001;
    }
}


location /friday {
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Host $host;
    proxy_pass http://172.17.42.1:2099;
}
```

```
docker restart nginx
```

### 11. 在 yiqikong-directory 数据库中增加相关记录

在 yiqikong-directory 的 address 表中增加 4 条记录，具体如下:

| site | type | url | port | path | id |
| --------------------------------------- | ---------------------------: | ----------------------------------- | ----------------------------------- | ----------------------- | ----------------------- |
| geneegroup | lims | 10.0.10.139 | 80 | /lims | 1 |
| geneegroup | ctrl-equipment | 10.0.10.139 | 80 | /ctrl-equipment | 2 |
| geneegroup | mq | 10.0.10.139 | 11300 | / | 3 |
| geneegroup | friday | 10.0.10.139 | 80 | /friday | 4 |

>site 字段为站点的 LAB\_ID

>type、port、path 字段为上表中固定的四种(注意每条记录中三个字段的对应关系)

>url 字段为 17Kong s1 服务器可以访问到的站点 URI (可以为 VPN IP、外网IP或域名)
