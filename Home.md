ZKConfig is config system based on zookeeper. It aim at syncing config for a cluster, those who share the same config.
## Why need this（为什么需要它）
When a large scale of servers share the same configuration and when some config changed, it is horrible to edit the config one by one. So is there any framework to solve this, here is ZKConfig system.

当大量服务器共享配置，且配置发生改变时，如果一个一个修改，那将是一场噩梦。因此，ZKConfig便是为此而生。

## Concept（概论）
There are three roles in ZKConfig: ZKConfig-Server, ZKConfig-Client and Zookeeper Server, they communicate like this:
ZKConfig包含三个角色： ZKConfig-Server、ZKConfig-Client和Zookeeper服务端，它们之间按照如下方式通讯:    
![架构图](https://github.com/shushanfx/zkconfig-server/blob/master/doc/framework-construction.png?raw=true)