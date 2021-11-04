Welcome to the self-learning-hbase wiki!

Hbase version: 2.3.6

> 本地无法连接云端HBase？
在hbase-site.xml中添加master的hostname, 如bigdata
```xml
<property>
    <name>hbase.master.hostname</name>
    <value>bigdata</value>
</property>
```

> Failed to create local dir /xxx/local/jars, DynamicClassLoader failed to init
```
去掉hbase-site.xml中的 hbase.tmp.dir 配置
```

> org.apache.hadoop.hbase.PleaseHoldException: Master is initializing

出现问题的原因是因为重装hbase, 或者是改主机hostname等原因, 旧的元数据信息没有删除
```
1. 打开zookeeper客户端, 如果是kafka带的zookeeper, 就是kafka/bin目录下的 zookeeper-shell.sh, 自带的zookeeper是zookeeper-client
./zookeeper-shell.sh hostname:2181 或者 zookeeper-client -server hostname:2181
2. 输入ls, 可以看到hbase目录
3. 输入ls /hbase, 其中meta-region-server就是要删除的文件
4. 执行删除命令rmr /hbase/meta-region-server
5. 退出zookeeper客户端, quit
6. 重启hbase, 问题解决
```

> 使用admin.tableExists一直卡住

可以尝试如下方法看到异常信息,
```
在类 RpcRetryingCallerImpl 的 callWithRetries 方法下的 ExceptionUtil.rethrowIfInterrupt(t) 打上断点即可看到异常信息,
如: Call to hostname/hostname_ip:16020 failed on connection exception: org.apache.hbase.thirdparty.io.netty.channel.AbstractChannel$AnnotatedConnectException: Connection refused: hostname/hostname_ip:16020
解决办法:
在hbase-site.xml中添加regionserver的hostname, 如bigdata
<property>
  <name>hbase.regionserver.hostname</name>
  <value>bigdata</value>
</property>
```
