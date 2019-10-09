种类 
Redis Remote Dictionary Server 远程字典服务



redis是一个key-value存储系统。和**Memcached**类似，它支持存储的value类型相对更多，包括string(字符串)、list(链表)、set(集合)、zset(sorted set --有序集合)和hash（哈希类型）与memcached一样，为了保证效率，数据都是缓存在**内存**中。区别的是redis会周期性的把更新的数据写入磁盘或者把修改操作写入追加的记录文件，并且在此基础上实现了master-slave(主从)同步。