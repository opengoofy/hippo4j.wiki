
## 启动 Server 端

导入 [Hippo4J 初始化 SQL 语句](https://github.com/acmenlt/dynamic-threadpool/blob/develop/hippo4j-server/conf/hippo4j_manager.sql)

[Hippo4J](https://github.com/acmenlt/dynamic-threadpool) 代码拉至本地，启动 [hippo4j-server](https://github.com/acmenlt/dynamic-threadpool/tree/develop/hippo4j-server) 模块下 ServerApplication 应用类

## 引入 Hippo4j Starter

SpringBoot 应用引入 Hippo4j Starter Jar（目前暂未发布正式版，请在本地打包 hippo4j-spring-boot-start 模块）

```xml
<dependency>
    <groupId>cn.hippo4j</groupId>
    <artifactId>hippo4j-spring-boot-starter</artifactId>
    <version>${hippo4j-spring-boot-starter.version}</version>
</dependency>
```



启动类上添加注解 `@EnableDynamicThreadPool`

```java
@SpringBootApplication
@EnableDynamicThreadPool
public class ExampleApplication {

    public static void main(String[] args) {
        SpringApplication.run(ExampleApplication.class, args);
    }

}
```



SpringBoot 应用配置文件添加：

```yaml
spring:
  profiles:
    active: dev
  application:
    name: dynamic-threadpool-example
  dynamic:
    thread-pool:
      # 服务端地址
      server-addr: http://localhost:6691
      # 租户 id, 对应 tenant 表
      namespace: prescription
      # 项目 id, 对应 item 表
      item-id: ${spring.application.name}
```



添加线程池配置类，动态线程池支持两种创建方式，通过 `DynamicThreadPoolWrapper` 或者 `@DynamicThreadPool` 注解修饰

```java
@Configuration
public class ThreadPoolConfig {
  
    public static final String MESSAGE_PRODUCE = "message-produce";
  
    public static final String MESSAGE_CONSUME = "message-consume";
  
    /**
     * {@link DynamicThreadPoolWrapper} 完成 Server 端订阅配置功能.
     *
     * @return
     */
    @Bean
    public DynamicThreadPoolWrapper messageCenterDynamicThreadPool() {
        return new DynamicThreadPoolWrapper(MESSAGE_CONSUME);
    }

    /**
     * 通过 {@link DynamicThreadPool} 修饰 {@link DynamicThreadPoolExecutor} 完成 Server 端订阅配置功能.
     * <p>
     * 由动态线程池注解修饰后, IOC 容器中保存的是 {@link DynamicThreadPoolExecutor}
     *
     * @return
     */
    @Bean
    @DynamicThreadPool
    public ThreadPoolExecutor dynamicThreadPoolExecutor() {
        return ThreadPoolBuilder.builder().threadFactory(MESSAGE_PRODUCE).dynamicPool().build();
    }

}
```



项目中使用上述定义的动态线程池

```java
@Resource
private ThreadPoolExecutor dynamicThreadPoolExecutor;
```

```java
@Resource
private DynamicThreadPoolWrapper messageCenterDynamicThreadPool;

ThreadPoolExecutor executor = messageCenterDynamicThreadPool.getExecutor();
```



至此，动态线程池的准备工作就算完成了



## 测试线程池动态变更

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
