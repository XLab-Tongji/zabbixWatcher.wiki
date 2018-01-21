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
| * private ZabbixService* | zabbixService
| * private ZabbixInfluxService  |zabbixInfluxService
| * private CsvBean |csvBean
| * private boolean |zabbixConnected
| * private boolean |influxConnected




#### Methods

> getZabbixConfig

* public String getZabbixConfig(Model model) *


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

* boolean setZabbixRequestSource() *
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

* com.xlab.service.imp*

_public class **ZabbixServicelmp** 

the realization of ZabbixService

#### Fields

| Modifier and Type | Field | Description |
| :-- | :-- | :-- |
| * private RestTemplateConfig *| restTemplateConfig
| * private ZabbixInfluxService * |zabbixInfluxService
| * private WebZabbixRequest *|webZabbixRequest

###Methods
> setZabbixRequestSource
 @Override
    public boolean setZabbixRequestSource(WebZabbixRequest webZabbixRequest) {
        this.webZabbixRequest = webZabbixRequest;
        return true;
    }

> setDiscoveryDelay
@Override
    public void setDiscoveryDelay(String delay,String itemprototype) {

        Search searchKey_host = SearchBuilder.newBuilder().paramEntry("key_", webZabbixRequest.getZabbixHostname()).build();
        Request request_hostget=RequestBuilder.newBuilder()
                .paramEntry("search",searchKey_host.getParams())
                .method("host.get")
                .build();
        String hostid=call(request_hostget).get("result").getAsJsonArray().get(0).getAsJsonObject().get("hostid").getAsString();
        Search searchKey_discovery = SearchBuilder.newBuilder().paramEntry("key_", itemprototype).build();
        Request request_get = RequestBuilder.newBuilder()
                .paramEntry("hostids",hostid)
                .paramEntry("search", searchKey_discovery.getParams())
                .paramEntry("searchWildcardsEnabled",true)
                .method("discoveryrule.get")
                .build();
        JsonArray result=call(request_get).get("result").getAsJsonArray();
        Iterator discovery_it=result.iterator();
        while(discovery_it.hasNext()) {
            JsonObject discovery_e=(JsonObject) discovery_it.next();
            Request request_update = RequestBuilder.newBuilder()
                    .paramEntry("itemid", discovery_e.get("itemid").getAsString())
                    .paramEntry("delay", delay)
                    .method("discoveryrule.update")
                    .build();
            JsonObject updateObj = call(request_update);
            Request request_getpro = RequestBuilder.newBuilder()
                    .paramEntry("discoveryids", discovery_e.get("itemid").getAsString())
                    .method("itemprototype.get")
                    .build();
            JsonArray result_prototype = call(request_getpro).get("result").getAsJsonArray();
            Iterator iterator = result_prototype.iterator();
            while (iterator.hasNext()) {
                JsonObject element = (JsonObject) iterator.next();
                Request request_delay = RequestBuilder.newBuilder()
                        .paramEntry("itemid", element.get("itemid").getAsString())
                        .paramEntry("delay", delay)
                        .method("itemprototype.update")
                        .build();
                JsonObject delayObj = call(request_delay);
            }
        }
    }
    


### ZabbixInfluxService

* com.xlab.service*

_public class **ZabbixInfluxService** 


>setInfluxRequestSource
*boolean setInfluxRequestSource(WebInfluxRequest webInfluxRequest)*

set the InfluxRequestSource

**returns**
boolbean

**parameters**
WebInfluxRequest webInfluxRequest

>insertEntity
* void insertEntity(Map entity,Map<String,String> tags,String measurement)*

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

    @Override
    public boolean setInfluxRequestSource(WebInfluxRequest webInfluxRequest) {
        this.webInfluxRequest=webInfluxRequest;
        return true;
    }

    >


>insertEntity
 
 @Override
    public void insertEntity(Map entity,Map<String,String> tags,String measurement) {
        if(entity!=null) {
            for (Object index : entity.keySet()) {
                Map<String, Object> fields = new HashMap<>();
                fields.put(((List)index).get(0).toString(),entity.get(index));
                influxRepository.insert(webInfluxRequest.getInfluxDbName(), measurement, tags, fields,Long.parseLong((String)((List)index).get(1)));
            }
        }
    }


>readData

 @Override
    public CsvBean readData(String measurement) {
        QueryResult.Series series=influxRepository.readData(webInfluxRequest.getInfluxDbName(),measurement);
        List<String> columns=series.getColumns();
        List<List<Object>>values=series.getValues();
        CsvBean csvBean=new CsvBean();
        csvBean.setColumns(columns);
        csvBean.setValues(values);
        csvBean.setName(series.getName());
        return csvBean;
    }


### ZabbixSchedule

*com.xlab.schedule*

_public class **ZabbixSchedule** 

set the Schedule to execute getAllItems function

#### Fields

| Modifier and Type | Field | Description |
| :-- | :-- | :-- |
| *public ZabbixService * | zabbixService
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
| *public  String *| method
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
| * private List<String>  *| columns
| * private List<List<Object>>  *| values
| * private String  *| name

#### Methods

>getName

**returns**
name

> getColumns


**returns**
List<String>

###  WebInfluxRequest
** com.xlab.entity.bean**
public class WebInfluxRequest

#### Fields
| Modifier and Type | Field | Description |
| :-- | :-- | :-- |
| * private String  *| influxUrl
| * private  String *| influxIp
| * private String  *| influxPort
| * private String  *| influxUsename
| * private String  *| influxUsePassword
| * private String  *| influxDbName

#### Methods

>getInfluxUrl

**returns**
http://"+influxIp+":"+influxPort

>getInfluxDbName


**returns**
influxDbName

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

