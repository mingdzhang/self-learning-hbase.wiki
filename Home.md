Welcome to the self-learning-hbase wiki!

Hbase version: 2.3.6

> 本地无法连接云端HBase？
在hbase-site.xml中添加hostname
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

