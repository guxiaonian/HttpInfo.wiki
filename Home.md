<div align="center">

## HttpInfo

**`Android`网络诊断工具**

[![Download](https://api.bintray.com/packages/guxiaonian/maven/http/images/download.svg) ](https://bintray.com/guxiaonian/maven/http/_latestVersion)
[![GitHub issues](https://img.shields.io/github/issues/guxiaonian/HttpInfo.svg)](https://github.com/guxiaonian/HttpInfo/issues)
[![GitHub forks](https://img.shields.io/github/forks/guxiaonian/HttpInfo.svg)](https://github.com/guxiaonian/HttpInfo/network)
[![GitHub stars](https://img.shields.io/github/stars/guxiaonian/HttpInfo.svg)](https://github.com/guxiaonian/HttpInfo/stargazers)
[![GitHub license](https://img.shields.io/github/license/guxiaonian/HttpInfo.svg)](http://www.apache.org/licenses/LICENSE-2.0)

## APP体验

![](./img/download.png)

</div>
<br>

# 调用方式

```java
  HttpModelHelper.getInstance()
                .init(getApplicationContext())
                .setChina(false)
                .setModelLoader(new HttpNormalUrlLoader())
                .setFactory()
                .addAll()
                .build()
                .startAsync(httpListener);

```