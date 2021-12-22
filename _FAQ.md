
## FAQ
### 更新代码后运行时服务端SQL报错

如果更新代码运行出错，大概率是因为项目新增或修改了表结构。

目前还在开发阶段，所以没有增量脚本，用户直接使用初始化脚本覆盖即可。**这种情况会持续到 1.0.0 正式版本发布**

初始化 SQL 脚本地址：[hippo4j_manager.sql](https://github.com/acmenlt/dynamic-threadpool/blob/develop/hippo4j-server/conf/hippo4j_manager.sql)