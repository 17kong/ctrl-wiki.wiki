# ctrl-reserve
reserve 微服务

##接口规范介绍
* REST 风格

## 添加预约接口
* URL `http://ip:port/reserve`

* method `POST`
  * 参数名称 类型 参数描述
  * `name` `string` `预约信息主题`
  * `type` `int` `类型``[必填]``0:预约，3：非预约`
  * `user` `int` `预约者ID``[必填]`
  * `sample_count` `int` `送样数`
  * `dtstart` `string` `预约开始时间[时间戳]``[必填]`
  * `dtend` `string` `预约结束时间[时间戳]``[必填]`
  * `project_lab` `int` `课题组ID``[必填]`
  * `purpose` `int` `用途``[必填]`
  * `project` `int` `关联项目ID``[必填]`
  * `description` `string` `备注`
  * `equipment` `int` `预约仪器ID``[必填]`
  * `site_id``[必填]`
  * `lab_id``[必填]`

## 删除预约接口
* URL `http://ip:port/reserve/0`
  * 因为之后可能扩展其他，所以这里的预约ID不由URL提供

* method `DELETE`
  * 参数名称 类型 参数描述
  * `id` `int` `需要删除预约的ID``[必填]``[这里的ID为yiqiong_id]`
  * `user` `int` `当前删除者的yiqikong_id``[必填]`

## 修改预约接口

* URL `http://ip:port/reserve/0`
  * 因为之后可能扩展其他，所以这里的预约ID不由URL提供
  * 和添加预约类似，不过需要传入预约的`yiqikong_id`

* method `POST`
  * 参数名称 类型 参数描述
  * `name` `string` `预约信息主题`
  * `type` `int` `类型``[必填]``0:预约，3：非预约`
  * `user` `int` `预约者ID``[必填]`
  * `sample_count` `int` `送样数`
  * `dtstart` `string` `预约开始时间[时间戳]``[必填]`
  * `dtend` `string` `预约结束时间[时间戳]``[必填]`
  * `project_lab` `int` `课题组ID``[必填]`
  * `purpose` `int` `用途``[必填]`
  * `project` `int` `关联项目ID``[必填]`
  * `description` `string` `备注`
  * `equipment` `int` `预约仪器ID``[必填]`
  * `site_id``[必填]`
  * `lab_id``[必填]`
  * `yiqikong_id``[必填]`