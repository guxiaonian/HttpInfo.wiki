# Host信息

> 本地host信息

## 数据格式

### 数据信息

```java
    "Host":{
        "status":200,
        "param":[
            "127.0.0.1 localhost",
            "::1 ip6-localhost"
        ],
        "totalTime":"3ms"
    }

```

### 具体信息

数据键|数据类型|数据解释|
---|-----|---|
status|int|执行结果,200表示成功|
param|JSONArray|详细信息|
totalTime|String|总消耗时间|