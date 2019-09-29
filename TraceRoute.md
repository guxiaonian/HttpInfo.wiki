# TraceRoute信息

> 服务TraceRoute

## 数据格式

### 数据信息

```java
    "TraceRoute":{
        "status":200,
        "totalTime":"81892ms",
        "traceRoute":[
            {
                "ttl":1,
                "ip":"192.168.1.1",
                "time":"3.17ms",
                "address":"私网地址"
            }
        ]
    }

```

### 具体信息

数据键|数据类型|数据解释|
---|-----|---|
status|int|执行结果,200表示成功|
totalTime|String|总消耗时间|
traceRoute|JSONArray|扫描结果|
ttl|int|生存时间|
ip|String|IP地址|
time|String|扫描时间|
address|String|IP归属地|