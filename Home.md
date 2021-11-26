Welcome to the self-learning-hbase wiki!

HBase version: 2.3.6

HBase是一个分布式列式存储数据库

编码语言: Java 95.7%

定义:
* RowKey: 行键, 一行数据的唯一标识
* Column Family: 列族
* Column: 列
* Column Qualifier: 列修饰符
* Timestamp: 时间戳
* KeyType: 键类型

一张表会有多个列族, 一个列族会有多个列, 一个明确的列 = 一个列族 + 一个列修饰符. 先有列族之后有列.

HBase的Key-Value结构:
Key = RowKey + Column Family + Column Qulifier + Timestamp + KeyType
Value = 实际的值


HBase架构图:

![](https://pic2.zhimg.com/80/v2-f9029a2beaf2b07d9ae949013ddca351_720w.jpg)

大致流程:
1. Client请求到Zookeeper
2. Zookeeper返回HRegionServer地址给Client
3. Client用得到的Zookeeper返回地址去请求HRegionServer
4. HRegionServer读写数据后返回给Client

* Client客户端, 提供了访问HBase的接口, 并维护了对应cache来加速HBase的访问
* Zookeeper存储HBase的元数据, 无论读写数据都是去Zookeeper里拿元数据告诉客户端去哪台机器读写数据
* HRegionServer是处理客户端的读写请求, 负责与HDFS底层交互
* HMaster会处理元数据的变更和监控RegionServer的状态

(HMaster会处理HRegion的分配和转移, 如果HRegion的数据量太大, HMaster会对拆分后的Region重新分配RegionServer. 如果发现失效的HRegion, 也会将失效的HRegion分配到正常的HRegionServer中)

HBase表 = HRegionServer + HRegionServer + ...

HRegionServer = HLog + HRegion + HRegion + ...

HRegion = Store + Store + ...

Store = Mem Store + StoreFile + StoreFile + ...

StoreFile = HFile + HFile + ...


一张大表根据RowKey切分到不同的HRegion上, HRegion属于某个HRegionServer, 

HRegion里有多个Store, 同一个列族的数据会在一个Store里,

Store里面有Mem Store和Store File, HBase在写数据时会先写到Mem Store, 当MemStore超过一定阈值, 会将内存内的数据刷到硬盘上, 形成StoreFile

StoreFile底层是以HFile的格式存储, HFile是HBase中KeyValue数据的存储格式.

在写Mem Store时候会写一份HLog, 防止机器宕机, 导致内存中的数据没刷到磁盘. HLog是顺序写磁盘的.

***

Coprocessor 协同处理器

HBase存在一定的缺陷例如无法简单的维护二级索引, 求和/排序/技术等简单操作需要通过Client走速度慢的MapReduce, 为了解决这些问题HBase提供了Coprocessor协处理器来让用户可以在server端运行自己的代码.

***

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

可以尝试在类 RpcRetryingCallerImpl 的 callWithRetries 方法下的 ExceptionUtil.rethrowIfInterrupt(t) 打上断点即可看到异常信息

如: Call to hostname/hostname_ip:16020 failed on connection exception: org.apache.hbase.thirdparty.io.netty.channel.AbstractChannel$AnnotatedConnectException: Connection refused: hostname/hostname_ip:16020

解决办法:
在hbase-site.xml中添加regionserver的hostname, 如bigdata

```xml
<property>
  <name>hbase.regionserver.hostname</name>
  <value>bigdata</value>
</property>
```
