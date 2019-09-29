# Net信息

> 手机网络信息

## 数据格式

### 数据信息

```java
    "Net":{
        "isNetworkAvailable":true,
        "netWorkType":"WIFI",
        "mobileType":"4G_LTE",
        "isWifiOpen":true,
        "wifiRssi":-56,
        "wifiLevel":3,
        "wifiLevelValue":"信号良",
        "ip":"192.168.1.199",
        "outputIp":"219.139.215.219",
        "outputIpCountry":"湖北省武汉市电信",
        "dns":"192.168.1.201",
        "outputDns":"220.249.245.92",
        "outputDnsCountry":"广东省深圳市联通",
        "isRoaming":false,
        "mobAsu":74,
        "mobDbm":-66,
        "mobLevel":4,
        "mobLevelValue":"信号优",
        "totalTime":"1062ms"
    }

```

### 具体信息

数据键|数据类型|数据解释|
---|-----|---|
isNetworkAvailable|boolean|网络状态|
netWorkType|String|网络类型|
mobileType|String|网络制式|
isWifiOpen|boolean|WIFI状态|
wifiRssi|int|WIFI信号强度|
wifiLevel|int|WIFI信号等级|
wifiLevelValue|String|WIFI信号评定|
ip|String|本地IP|
outputIp|String|出口IP|
outputIpCountry|String|出口IP归属地|
dns|String|本地DNS|
outputDns|String|出口DNS|
outputDnsCountry|String|出口DNS归属地|
isRoaming|boolean|漫游状态|
mobAsu|int|手机信号电平值|
mobDbm|int|手机信号强度|
mobLevel|int|手机信号等级|
mobLevelValue|String|手机信号评定|
mobAsu|String|总消耗时间|