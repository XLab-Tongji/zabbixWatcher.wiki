# Detailed Design

## 过程流设计
- 配置zabbix序列图
![zabbixconfig](https://raw.githubusercontent.com/XLab-Tongji/zabbixWatcher/master/images/detail/zabbixconfig.png)
- 配置influxdb序列图
![influxdbconfig](https://raw.githubusercontent.com/XLab-Tongji/zabbixWatcher/master/images/detail/influxdbconfig.png)
- 查询下载序列图
![searchanddownload](https://raw.githubusercontent.com/XLab-Tongji/zabbixWatcher/master/images/detail/searchanddownload.png)

## 类设计

项目类图如下：
![class](https://raw.githubusercontent.com/XLab-Tongji/zabbixWatcher/master/images/detail/class.png)
### ZabbixController

*com.xlab.controller*

_public class **ZabbixController** 


#### Fields

| Modifier and Type | Field | Description |
| :-- | :-- | :-- |
| *private ZabbixService* | zabbixService
| *private ZabbixInfluxService*  |zabbixInfluxService
| *private CsvBean* |csvBean
| *private boolean* |zabbixConnected
| *private boolean* |influxConnected




#### Methods

> getZabbixConfig

*public String getZabbixConfig(Model model)*


**returns**
zabbixconfig


**parameters**

Model model



> getInfluxConfig


**returns**
influxdbconfig

**parameters**
Model model


### ZabbixService

*com.xlab.service*

_public class **ZabbixService** 

#### Methods

> setZabbixRequestSource

*boolean setZabbixRequestSource()*
set the ZabbixRequestSource
**returns**
boolbean

**parameters**
WebZabbixRequest webZabbixRequest

> setDiscoveryDelay
*void setDiscoveryDelay(String delay,String itemprototype)*

set the DiscoveryDelay


*returns*
void

**parameters**
String ,String 

### ZabbixServicelmp

*com.xlab.service.imp*

_public class **ZabbixServicelmp** 

the realization of ZabbixService

#### Fields

| Modifier and Type | Field | Description |
| :-- | :-- | :-- |
| *private RestTemplateConfig*| restTemplateConfig
| *private ZabbixInfluxService* |zabbixInfluxService
| *private WebZabbixRequest*|webZabbixRequest

###Methods
> setZabbixRequestSource

> setDiscoveryDelay

### ZabbixInfluxService

*com.xlab.service*

_public class **ZabbixInfluxService** 


>setInfluxRequestSource
*boolean setInfluxRequestSource(WebInfluxRequest webInfluxRequest)*

set the InfluxRequestSource

**returns**
boolbean

**parameters**
WebInfluxRequest webInfluxRequest

>insertEntity
*void insertEntity(Map entity,Map<String,String> tags,String measurement)*

insert the Entity to Influx

**returns**
void 

**parameters**
Map entity,Map<String,String> tags,String measurement

>readData
*CsvBean readData(String measurement)*
read the Data

**returns**
CsvBean

**parameters**
String measurement

### ZabbixInfluxServiceImp.java

*com.xlab.service.imp*

_public class **ZabbixInfluxServiceImp** 
the realization of ZabbixInfluxService

#### Fields

| Modifier and Type | Field | Description |
| :-- | :-- | :-- |
| *private InfluxRepository* | influxRepository
| *private  WebInfluxRequest* | webInfluxRequest

#### Methods

>setInfluxRequestSource

>insertEntity
 
### ZabbixSchedule

*com.xlab.schedule*

_public class **ZabbixSchedule** 

set the Schedule to execute getAllItems function

#### Fields

| Modifier and Type | Field | Description |
| :-- | :-- | :-- |
| *public ZabbixService* | zabbixService
| *privateZabbixInfluxService* | zabbixInfluxService
| *private string* | influxdbIp
| *private string* | influxdbPort
| *private string* | influxdbUser
| *private string* | influxdbPwd
| *private string* | influxdbDbName

#### Methods

>init

**returns**
void 

init the allocation of zabbix and influx

>getAllItems

**returns**
void 

get All Items of ZabbixService

### Request
*com.xlab.entity*
_public class **Request **_

#### Fields
| Modifier and Type | Field | Description |
| :-- | :-- | :-- |
| *public  String*| method
| *private string* | auth
| *private Integer* | id

#### Methods

>getJsonrpc

**returns**
getJsonrpc

>setJsonrpc

**returns**
void 

### Search
*com.xlab.entity*
_public class **Search **_

#### Fields
| Modifier and Type | Field | Description |
| :-- | :-- | :-- |
| *public  Map<String,Object> *| params

#### Methods

>getParams

**returns**
 Map<String, Object>

 >putParams


**returns**
void

**parameters**

String key,Object value

### CsvBean

**com.xlab.entity.bean**
public class CsvBean

#### Fields
| Modifier and Type | Field | Description |
| :-- | :-- | :-- |
| *private List<String>*| columns
| *private List<List<Object>>*| values
| *private String*| name

#### Methods

>getName

**returns**
name

> getColumns


**returns**
List<String>

###  WebInfluxRequest
**com.xlab.entity.bean**
public class WebInfluxRequest

#### Fields
| Modifier and Type | Field | Description |
| :-- | :-- | :-- |
| *private String*| influxUrl
| *private  String*| influxIp
| *private String*| influxPort
| *private String*| influxUsename
| *private String*| influxUsePassword
| *private String*| influxDbName

#### Methods

>getInfluxUrl

**returns**
http://"+influxIp+":"+influxPort

>getInfluxDbName


**returns**
influxDbName

### WebItemRequest
**com.xlab.entity.bean**
public class WebItemRequest

#### Fields
| Modifier and Type | Field | Description |
| :-- | :-- | :-- |
| *private String*| item

#### Methods
>getItem

**returns**
String

> setItem

**returns**
void

**parameters**
String

### WebZabbixRequest
**com.xlab.entity.bean**
public class WebZabbixRequest implements Serializable

#### Methods

>setZabbixIp

***returns**
void

>getZabbixPort

**returns**
String

### InfluxRepository
**com.xlab.dao**
public interface InfluxRepository

#### Methods

>influxBuilder
build a connection to influxDb
**returns**
InfluxDB 

**parameters**

String username, String password, String database, String url

>insert
insert data to influxdb

**returns**
void

**parameters**

String database, String measurement, Map<String, String> tags, Map<String, Object> fields,long time

>createPolicy

**returns**
void

**parameters**
String name,String database,String duration,String replication

>createPolicy

**returns**
void

**parameters**
String name,String database,String duration,String replication

>readData

**returns**
QueryResult.Series

**parameters**

String database,String measurement

