

## 如何运行 Demo？

目前动态线程池功能已经完成，可以直接把代码拉到本地运行。导入 [Hippo4J 初始化 SQL 语句](https://github.com/acmenlt/dynamic-threadpool/blob/develop/hippo4j-server/conf/hippo4j_manager.sql)

1. 启动 [hippo4j-server](https://github.com/acmenlt/dynamic-threadpool/tree/develop/hippo4j-server) 模块下 ServerApplication 应用类

2. 启动 [hippo4j-example](https://github.com/acmenlt/dynamic-threadpool/tree/develop/hippo4j-example) 模块下 ExampleApplication 应用类


通过接口修改线程池中的配置。HTTP POST 路径：http://localhost:6691/hippo4j/v1/cs/configs ，Body 请求体如下：

```json
{
    "ignore": "tenantId、itemId、tpId 代表唯一线程池，请不要修改",
    "tenantId": "prescription",
    "itemId": "dynamic-threadpool-example",
    "tpId": "message-produce",
    "coreSize": 10,
    "maxSize": 15,
    "queueType": 9,
    "capacity": 100,
    "keepAliveTime": 10,
    "rejectedType": 3,
    "isAlarm": 0,
    "capacityAlarm": 81,
    "livenessAlarm": 82
}
```



接口调用成功后，观察 hippo4j-example 控制台日志输出，日志输出包括不限于此信息即为成功

```tex
[🔥 MESSAGE-PRODUCE] Changed thread pool. 
coreSize :: [2 => 10], maxSize :: [10 => 15], queueType :: [ArrayBlockingQueue => ResizableCapacityLinkedBlockIngQueue], capacity :: [200 => 200], keepAliveTime :: [25 => 10], rejectedType :: [AbortPolicy => DiscardPolicy]
```



另外，当 Client 集群部署时，可以选择修改所有实例或某一实例

修改请求路径：http://localhost:6691/hippo4j/v1/cs/configs?identify=xxx ，Body 体同上

identify：Client 端 ip:port。identify 参数不传或为空，会修改该线程池 Client 集群下所有线程池实例参数



## 报警通知

现阶段已集成钉钉、企业微信、飞书消息推送，后续会持续接入邮箱、短信等通知渠道


