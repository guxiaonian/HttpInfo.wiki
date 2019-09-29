# NsLookup信息

> 服务NsLookup

## 数据格式

### 数据信息

```java
    "NsLookup":{
        "totalTime":"14007ms",
        "status":200,
        "localDns":[
            {
                "ip":"192.168.1.201",
                "param":"私网地址"
            },
            {
                "ip":"192.168.1.1",
                "param":"私网地址"
            }
        ],
        "strategy":[
            {
                "strategyParam":"默认策略",
                "strategyAddress":"www.baidu.com",
                "strategyStatus":200,
                "strategyTime":"2605ms",
                "strategyIp":[
                    {
                        "ip":"180.97.33.107",
                        "param":"中国江苏省中国电信"
                    },
                    {
                        "ip":"180.97.33.108",
                        "param":"中国江苏省中国电信"
                    }
                ]
            },
            {
                "strategyParam":"指定DNS192.168.1.201",
                "strategyAddress":"www.baidu.com",
                "strategyStatus":200,
                "strategyTime":"5171ms",
                "strategyIp":[
                    {
                        "ip":"180.97.33.108",
                        "param":"中国江苏省中国电信"
                    },
                    {
                        "ip":"180.97.33.107",
                        "param":"未知"
                    }
                ]
            },
            {
                "strategyParam":"指定DNS192.168.1.1",
                "strategyAddress":"www.baidu.com",
                "strategyStatus":200,
                "strategyTime":"6004ms",
                "strategyIp":[
                    {
                        "ip":"180.97.33.107",
                        "param":"中国江苏省中国电信"
                    },
                    {
                        "ip":"180.97.33.108",
                        "param":"未知"
                    }
                ]
            }
        ]
    }

```

### 具体信息

数据键|数据类型|数据解释|
---|-----|---|
totalTime|String||
totalTime|String||
totalTime|String||