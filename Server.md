zkconfig-server is a module to manage config list. It is easy to start a zkconfig server, more info please refer to [here](https://github.com/shushanfx/zkconfig-server)
## Config Properties
When starting a server you can inject your config via a yaml file. here is the detail information for yaml file:
```yaml
zookeeper:
  # servers, separate by ,
  servers: 10.110.28.204:2181
  # the path to store the config data.
  path: /zkconfig/config
  # connect timeout
  connectTimeout: 30000
  # the connection path to store the connection information for client. 
  connectionPath: /zkconfig/connection
  scheme: digest
  username: zkconfig
  password: zkconfig
# default config.
spring:
  freemarker:
    settings:
      dateFormat: yyyy-MM-dd
      timeFormat: HH:mm:ss
      datetimeFormat: yyyy-MM-dd HH:mm:ss
    request-context-attribute: request
```

## What it looks like ?
### index page
![](https://github.com/shushanfx/zkconfig-server/blob/master/doc/zkconfig-server-index.png?raw=true)
### zconfig page
![](https://github.com/shushanfx/zkconfig-server/blob/master/doc/zkconfig-server-zconfig.png?raw=true)
### zconfig edit page
![](https://github.com/shushanfx/zkconfig-server/blob/master/doc/zkconfig-server-zconfig-edit.png?raw=true)
### zconnection page
![](https://github.com/shushanfx/zkconfig-server/blob/master/doc/zkconfig-server-zconnection.png?raw=true)