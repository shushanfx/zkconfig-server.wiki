ZKConfig is a config system based on zookeeper. It aims at syncing config for a cluster that share a same config.

## Why we need this（为什么需要它）
When a large scale of servers share a same configuration and some configuration is changed, it is horrible to modify the config one by one. therefore is there a framework to handle this, so ZKConfig comes.

当大量服务器共享配置，且配置发生改变时，如果一个一个修改，那将是一场噩梦。因此，ZKConfig便是为此而生。

## Concept（概论）
There are three roles in ZKConfig: ZKConfig-Server, ZKConfig-Client and Zookeeper cluster, they connect like this:
ZKConfig包含三个角色： ZKConfig-Server、ZKConfig-Client和Zookeeper集群，它们之间按照如下方式通讯:    
![架构图](https://github.com/shushanfx/zkconfig-server/blob/master/doc/framework-construction.png?raw=true)

* ZKConfig-Server read config from the Zookeeper cluster, and set the config back to the Zookeeper cluster;
* ZKConfig-Client just read config from the Zookeeper cluster;
* While ZKConfig-Service set config to Zookeeper cluster, A notification will be sent from cluster to ZKConfig-Client, and the event handle will be called in ZKConfig-Client.

## Struct (结构)
ZKConfig has two main components: ZConfig and ZConnection, ZConfig is an config container, contains config content and other base information(eg. modified time). ZConnection is an object, represent a client connect to the zookeeper via zkconfig-client.
ZKConfig 包含两个主要组件，ZConfig和ZConnection。 ZConfig是一个配置容器，包含了配置的内容和其他的一些基本信息信息（如修改时间）. ZConnection是一个客户端通过zkconfig-client连接zookeeper的实例。
### ZConfig
An instance for a config: Base information and config content. Base information are：
配置实例：包括基本信息和配置的内容，其中基本信息包括：
* created time（创建时间）
* modified time（修改时间）
* creator （创建人）
* modifier （修改人）
* description （描述）
* history, content of different versions in history.(历史版本，不同版本的的内容)
### ZConnection
An instance for a connection: if a new client connect to a server, a connection instance will be created dynamically.
连接实例： 当客户端连接server时，一个新的连接实例会被动态创建。

## Config content
ZConfig支持三种格式的配置：java properties、json、yaml。客户端程序只需要调用想用的解析器即可完成content的解析。解析流程如下：
![](https://github.com/shushanfx/zkconfig-server/blob/master/doc/parse.png?raw=true)
解析之后的对象为ZKConfig实例，可以通过该实例提供的默认方法可以快速访问config内容。方法如下：
```javascript
getList(path, defaultValue ?)
getString(path, defaultValue ? )
getBoolean(path, defaultValue ? )
getInteger(path, defaultValue ? )
getFloat(path, defaultValue ? )
getObject(path, defaultValue ?)
// for js only.
get(path, defaultValue ? ) 
```

