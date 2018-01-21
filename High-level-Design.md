# 概要设计规约

## 原型设计

- 欢迎界面
![welcome](https://raw.githubusercontent.com/VVphe/ZabbixWatcherDoc/master/images/welcome.png)

- 配置界面
![configuration](https://raw.githubusercontent.com/VVphe/ZabbixWatcherDoc/master/images/configuration.png)

- 搜索界面
![search](https://raw.githubusercontent.com/VVphe/ZabbixWatcherDoc/master/images/search.png)


## 业务架构

ZabbixWatcher UI层处理用户的点击与输入，与后端交互；Controll层处理业务逻辑，如下载、查询等功能；model层主要为javaBean，实现前端输入的映射以及json数据的封装。
Zabbix server UI层为zabbix的简单配置，如item配置和host配置等；Controll层对外提供了zabbix api；model层为连接zabbix的mysql数据库，zabbix server与zabbix web均需与其交互。
Influxdb UI层为常用类似sql语句，如建表、查询等；Controll层提供influxdb api，可实现数据的插入、measurement建立与策略创建等。
![business architecture](https://raw.githubusercontent.com/VVphe/ZabbixWatcherDoc/master/images/bussiness.png)


## 技术架构

本项目UI前端为浏览器，后端采用spring boot框架，利用influxdb-java库对数据库进行操作，并使用RestTemplate向zabbix server发送请求。
![technology architecture](https://raw.githubusercontent.com/VVphe/ZabbixWatcherDoc/master/images/technoly.png)

## 部署结构

项目部署分为ZabbixWatcher部署以及必要的zabbix部署，ZabbixWatcher通过调用zabbix api实现核心功能。本项目部署均基于docker(zabbix agent除外)。
![deployment topology](https://raw.githubusercontent.com/VVphe/ZabbixWatcherDoc/master/images/deployment.png)

## 数据建模

### 数据库设计

EDR如下：
![ERD](https://raw.githubusercontent.com/XLab-Tongji/zabbixWatcher/master/images/highlevel/ERD.png)

项目采用influxdb存储数据，influxdb可有效利用于时序序列持久化存储。存储结构如下，Point代表一条数据，由时间戳(time)、数据(field)、标签(tags)组成，即
![influxdb](https://raw.githubusercontent.com/VVphe/ZabbixWatcherDoc/master/images/influxdb.png)

同一类型监控项汇总至同一个表(measurement)，例如cpu负载与cpu使用率均存储于表cpu，简化表结构，目前共形成以下measurements：
![influxdb](https://raw.githubusercontent.com/VVphe/ZabbixWatcherDoc/master/images/measurements.png)

同一表中不同类型监控项以tag区分，例如表示cpu负载的数据tag="cpu load"，表示cpu使用率的数据tag="cpu used"
![influxdb](https://raw.githubusercontent.com/VVphe/ZabbixWatcherDoc/master/images/tags.png)

## 接口规约

The specifications of interfaces used in interactions among subsystems, here gives a RESTful example in the style of [Swagger](https://swagger.io/):

---
### */zabbix*   

#### 接口描述

Handle the configuration of zabbix.

| | |
|-|-|
| Request Method | Get |
| Authorization | Required |


#### 参数

| Name | Located in | Description | Required | Schema |
|:-:|:-:|:-|:-:|:-|
| zabbixIp | query | zabbix server ip | Yes | string |
| zabbixPort | query | zabbix server port | Yes | string |
| zabbixUsername | query | zabbix server username | Yes | string |
| zabbixPassword | query | zabbix server password | Yes | string |
| zabbixHostname | query | the target host | Yes | string |

#### 返回结果

| Code | Description | 
|:----:|:--------|
| 200 | Successful response | 

#### 示例请求

```
http://localhost:8080/zabbix?zabbixIp=202.120.167.198&zabbixPort=8088&zabbixUsername=Admin&zabbixPassword=zabbix&zabbixHostname=rjxy-dqf-web.tongji.edu.cn
```

#### 示例结果

```
<script>alert("Zabbix connect succeeded!Please enter influxdb configuration.");location.href="/zabbix";</script>
```
---

### */influx*   

#### 接口描述

Handle the configuration of influxdb.

| | |
|-|-|
| Request Method | Get |
| Authorization | Required |


#### 参数

| Name | Located in | Description | Required | Schema |
|:-:|:-:|:-|:-:|:-|
| influxIp | query | influxdb ip | Yes | string |
| influxPort | query | influxdb port | Yes | string |
| influxUsername | query | influxdb username | Yes | string |
| influxPassword | query | influxdb password | Yes | string |
| influxDbName | query | influxdb database | Yes | string |

#### 返回结果

| Code | Description | 
|:----:|:--------|
| 200 | Successful response | 

#### 示例请求

```
http://localhost:8080/influx?influxIp=202.120.167.198&influxPort=8086&influxUsername=root&influxPassword=root&influxDbName=zabbix2
```

#### 示例结果

```
<script>alert("Influxdb connect succeeded!Please enter zabbix configuration.");location.href="/influx";</script>
```
---

### */search*   

#### 接口描述

Load the data of measurement into a javaBean.

| | |
|-|-|
| Request Method | Get |


#### 参数

| Name | Located in | Description | Required | Schema |
|:-:|:-:|:-|:-:|:-|
| item | query | the measurement of which item user want to search | Yes | string |

#### 返回结果

| Code | Description | 
|:----:|:--------|
| 200 | Successful response | 

#### 示例请求

```
http://localhost:8080/search?item=disk
```

#### 示例结果

```
<script language="javascript"> location.href="/csvshow";</script>
```
---

### */csvshow*   

#### 接口描述

Load the data of measurement into a javaBean.

| | |
|-|-|
| Request Method | Get |

#### 返回结果

| Code | Description | 
|:----:|:--------|
| 200 | Successful response | 

#### 示例请求

```
http://localhost:8080/csvshow
```

#### 示例结果

```
<!DOCTYPE html>

<html>
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
    <title>Item</title>
</head>
<body>
<div>
    <a href="/download" target="_blank">Download</a>
</div>
<div>
<table>
    <tr>
        <td>time</td>
        <td>type</td>
        <td>vfs.fs.size[/,pused]</td>
        <td>vfs.fs.size[/boot,pused]</td>
        <td>vfs.fs.size[/var/lib/docker/overlay,pused]</td>
        <td>vfs.fs.size[/var/lib/docker/plugins,pused]</td>
    </tr>
    <tr>
        <td>2018-01-17T08:51:04Z</td>
        <td>disk used</td>
        <td>24.2581</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>2018-01-17T08:51:11Z</td>
        <td>disk used</td>
        <td>24.2580</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
</table>
</div>

</body>
</html>
```
---

### */download*   

#### 接口描述

Download data as .csv files.

| | |
|-|-|
| Request Method | Get |

#### 返回结果

| Code | Description | 
|:----:|:--------|
| 200 | Successful response | 

#### 示例请求

```
http://localhost:8080/download
```

#### 示例结果

```
<!DOCTYPE html>

<html lang="en">
<head>
    <meta charset="UTF-8" />
    <title>Download</title>
</head>
<body>
<h2>It's Downloading now!</h2>
</body>
</html>
```
---