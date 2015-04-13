##### 前言
当flash或silverlight客户端请求远程的tcp服务时，其内部会先尝试访问远程端的策略文件端口获取访问策略权限描述。如果要支持flash或silverlight的客户端，必须架设相应的策略服务。

###### 启动Flex策略服务
FlexPolicyServer提供了Flex的策略服务，实例化并启动监听即可
```
var flexPolicyServer = new NetworkSocket.Policies.FlexPolicyServer();
flexPolicyServer.StartListen();
```

###### 启动silverlight策略服务
SilverlightPolicyServer提供了silverlight的策略服务，实例化并启动监听即可
```
var silverlightPolicyServer = new NetworkSocket.Policies.SilverlightPolicyServer();
silverlightPolicyServer.StartListen();
```