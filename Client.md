A client is the one that connect to the zookeeper server. when the client connect to the zookeeper server, the config content will be fetched and a watch will be set at the same time. what's more, a connection information will be established immediately. So in the zkconfig server page, you can see the connection information in the connection page.
## Config
The config looks like this:
```properties
#server urls, seperated by comma(,)
servers=10.110.28.204:2181
schema=digest
username=username
password=password
# the path to get config
path=/zkconfig/config/beijing
# is notify the server
monitor=true
# monitor path
monitorPath=/zkconfig/connection
```
## java
A java program can looks like this:
```java
        ZKConfigClient client = new ZKConfigClient();
        client.setServers("10.110.28.204:2181");
        client.setPath("/zkconfig/config/beijing");
        client.setMonitor(true);
        client.setMonitorPath("/zkconfig/connection");
        client.addListener(new ZKConfigDataListener() {
            public void handle(ZKConfig config) {
                System.out.println("Read value from name: " + config.getString("name", "defaultValue"));
            }
            public void error(ZKConfigError error, Throwable e){
                System.out.println(error);
            }
        });
        client.connect();
```
More information please refer to [zkconfig-client](https://github.com/shushanfx/zkconfig-client)
## node
A node program can looks like this:
```javascript
var ZKConfig = require("zkconfig-client-node");
 
var client = new ZKConfig.Client("127.0.0.1:2181", {
    path: "/zkconfig/config/dev",
    monitor: true,
    monitorPath: "/zkconfig/connection",
    username: "zkconfig",
    password: "zkconfig"
});
client.on("connected", function(){
    // connected 
    console.info("connected");
});
client.on("data", function(config){
    // get a config object. 
    console.info("name: " + config.get("name")); 
});
client.connect();
```
More information please refer to [zkconfig-client-node]