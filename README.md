- 原视频链接：[【GeekHour】一小时Redis教程 ]( https://www.bilibili.com/video/BV1Jj411D7oG/?share_source=copy_web&vd_source=20c8f1655a2680358e55c12d1cdf81c1)
# Redis 安装和配置

如果是 WSL 的 Redis 配置，可参考：

- 安装参考：[redis安装](https://www.cnblogs.com/geekbruce/articles/18922198)
- 配置参考：[clash环境下wsl配置端口以及端口监听自启动](https://yezihack.github.io/posts/wsl-clash-proxy/)

---

## 1. Redis 启动

- `redis-server`  
  注释：启动 Redis 服务端。

- `redis-cli`  
  注释：启动 Redis 命令行客户端。

- `redis-cli --raw`  
  注释：使用原生输出格式，中文显示更直观。

---

## 2. 字符串（String）

- `SET key value`  
  注释：设置键值；若 `key` 已存在会覆盖旧值。

- `SETNX key value`  
  注释：仅当 `key` 不存在时设置。

- `GET key`  
  注释：获取 `key` 的值。

- `DEL key`  
  注释：删除指定 `key`。

- `EXISTS key`  
  注释：判断 `key` 是否存在（存在返回 `1`，不存在返回 `0`）。

- `INCR key`  
  注释：将 `key` 的值自增 1（仅适用于整数值）。

- `KEYS *`  
  注释：查询所有键；生产环境慎用（可能阻塞）。

- `EXPIRE key seconds`  
  注释：为 `key` 设置过期时间（秒）。

- `SETEX key seconds value`  
  注释：设置值并同时设置过期时间（秒）。

- `PERSIST key`  
  注释：移除 `key` 的过期时间。

- `TTL key`  
  注释：查看剩余过期时间（秒）。

- `PTTL key`  
  注释：查看剩余过期时间（毫秒）。

- `MOVE key db`  
  注释：将 `key` 移动到目标数据库编号 `db`。

- `RENAME key newkey`  
  注释：将 `key` 重命名为 `newkey`（若存在会覆盖）。

- `RENAMENX key newkey`  
  注释：仅当 `newkey` 不存在时重命名。

- `FLUSHALL`  
  注释：清空所有数据库中的全部键（危险命令）。

- `SCAN cursor [MATCH pattern] [COUNT count]`  
  注释：增量扫描键，推荐用于替代 `KEYS *`。

---

## 3. 列表（List）

- `LPUSH key value`  
  注释：从左侧插入元素。

- `RPUSH key value`  
  注释：从右侧插入元素。

- `LRANGE key start end`  
  注释：按区间读取元素，`end=-1` 表示读取到末尾。

- `LPOP key`  
  注释：弹出并删除头部 1 个元素。

- `LPOP key count`  
  注释：弹出并删除头部 `count` 个元素。

- `RPOP key`  
  注释：弹出并删除尾部 1 个元素。

- `LLEN key`  
  注释：返回列表长度。

- `LTRIM key start end`  
  注释：仅保留 `[start, end]` 区间元素。

---

## 4. 集合（Set）

- `SADD collection value`  
  注释：向集合添加 1 个成员。

- `SADD collection value1 value2`  
  注释：向集合一次添加多个成员。

- `SMEMBERS collection`  
  注释：查看集合全部成员。

- `SISMEMBER collection key`  
  注释：判断成员是否在集合中。

- `SREM collection key`  
  注释：删除集合中的成员。

- `SINTER collection1 collection2 collection3`  
  注释：返回多个集合的交集。

- `SINTERSTORE destination collection1 collection2 collection3`  
  注释：将交集保存到 `destination`。

- `SUNION collection1 collection2 collection3`  
  注释：返回多个集合的并集。

- `SUNIONSTORE destination collection1 collection2 collection3`  
  注释：将并集保存到 `destination`。

---

## 5. 有序集合（ZSet）

- `ZADD collection 10 user1 20 user2 30 user3`  
  注释：添加成员并按 `score` 自动排序。

- `ZRANGE collection 0 -1`  
  注释：按排名区间查询成员。

- `ZRANGE collection 0 -1 WITHSCORES`  
  注释：查询成员并同时返回 `score`。

- `ZSCORE collection user1`  
  注释：查看成员的 `score`。

- `ZRANK collection user1`  
  注释：正向排名（从小到大，起始为 0）。

- `ZREVRANK collection user1`  
  注释：反向排名（从大到小，起始为 0）。

- `ZREM collection user1 user2`  
  注释：删除一个或多个成员。

- `ZCARD collection`  
  注释：返回有序集合成员总数。

- `ZCOUNT collection 0 100`  
  注释：统计 `score` 在 `[0,100]` 区间的成员数。

- `ZRANGEBYSCORE collection 0 100 WITHSCORES`  
  注释：按 `score` 区间查询成员并返回分数。

- `ZINCRBY collection 5 user1`  
  注释：给成员分数增加增量（可为负数）。

---

## 6. 哈希（Hash）

- `HSET collection key1 value1`  
  注释：设置字段 `key1` 的值为 `value1`。

- `HSET collection key2 value2`  
  注释：设置字段 `key2` 的值为 `value2`。

- `HGET collection key1`  
  注释：获取字段 `key1` 的值。

- `HGET collection key2`  
  注释：获取字段 `key2` 的值。

- `HGETALL collection`  
  注释：获取哈希中全部字段和值。

- `HDEL collection key1`  
  注释：删除字段 `key1`。

- `HEXISTS collection key1`  
  注释：判断字段 `key1` 是否存在。

- `HKEYS collection`  
  注释：获取哈希中全部字段名。

- `HLEN collection`  
  注释：获取哈希中字段总数。

---

## 7. 发布订阅（Pub/Sub）

- `SUBSCRIBE channel1 channel2`  
  注释：订阅 `channel1`、`channel2` 两个频道。

- `PUBLISH channel1 "message1"`  
  注释：向频道 `channel1` 发布消息。

- `PUBLISH channel2 "message2"`  
  注释：向频道 `channel2` 发布消息。

- `UNSUBSCRIBE channel1`  
  注释：取消订阅 `channel1`（不传频道则取消全部）。

---

## 8. 消息队列（Stream）

- `XADD geekhour * message "Hello, Stream!"`  
  注释：向 Stream `geekhour` 添加消息，`*` 表示自动生成消息 ID。

- `XLEN geekhour`  
  注释：查看 Stream 中消息总数。

- `XDEL geekhour 1710000000000-0`  
  注释：删除指定 ID 的消息（示例 ID）。

- `XTRIM geekhour MAXLEN 0`  
  注释：裁剪 Stream，保留 0 条（即清空）。

- `XRANGE geekhour - + COUNT 10`  
  注释：按 ID 区间查询前 10 条消息（`-` 最小，`+` 最大）。

- `XREAD COUNT 2 BLOCK 1000 STREAMS geekhour 0`  
  注释：从 ID `0` 起读取，最多 2 条，阻塞 1000ms。

- `XREAD COUNT 2 BLOCK 1000 STREAMS geekhour $`  
  注释：从最新位置开始读取后续新消息。

- `XGROUP CREATE geekhour group1 0 MKSTREAM`  
  注释：创建消费者组 `group1`，从 ID `0` 开始消费；流不存在时自动创建。

- `XINFO GROUPS geekhour`  
  注释：查看 `geekhour` 的消费者组信息。

- `XGROUP CREATECONSUMER geekhour group1 consumer1`  
  注释：在组 `group1` 中创建消费者 `consumer1`。

- `XGROUP CREATECONSUMER geekhour group1 consumer2`  
  注释：在组 `group1` 中创建消费者 `consumer2`。

- `XREADGROUP GROUP group1 consumer1 COUNT 2 BLOCK 1000 STREAMS geekhour >`  
  注释：`consumer1` 读取 `group1` 的新消息（`>` 表示只读未投递消息）。

- `XACK geekhour group1 1710000000000-0`  
  注释：确认消息已消费，防止消息停留在 Pending 列表。

---

## 9. 地理空间（GEO）

- `GEOADD city 116.4074 39.9042 "Beijing"`  
  注释：向 `city` 添加成员 `Beijing`（经度 116.4074，纬度 39.9042）。

- `GEOADD city 121.4737 31.2304 "Shanghai"`  
  注释：向 `city` 添加成员 `Shanghai`（经度 121.4737，纬度 31.2304）。

- `GEOPOS city "Beijing"`  
  注释：查看成员 `Beijing` 的坐标位置。

- `GEODIST city "Beijing" "Shanghai"`  
  注释：计算两地距离，默认单位为米。

- `GEODIST city "Beijing" "Shanghai" KM`  
  注释：计算两地距离，单位为千米。

- `GEOSEARCH city FROMMEMBER "Beijing" BYRADIUS 1000 m`  
  注释：以 `Beijing` 为中心，查询半径 1000 米内成员。

- `GEOSEARCH city FROMLONLAT 116.4074 39.9042 BYBOX 1000 1000 m`  
  注释：以给定经纬度为中心，查询 1000m x 1000m 范围成员。

---

## 10. HyperLogLog

- `PFADD course git docker redis`  
  注释：向 HyperLogLog `course` 添加元素 `git`、`docker`、`redis`。

- `PFADD course2 git docker redis fastapi`  
  注释：向 HyperLogLog `course2` 添加元素 `git`、`docker`、`redis`、`fastapi`。

- `PFCOUNT course`  
  注释：返回 HyperLogLog `course` 中不同元素的近似数量。

- `PFMERGE course2 course`  
  注释：将 `course` 合并到 `course2`。

- `PFMERGE course3 course course2`  
  注释：将 `course` 与 `course2` 合并到 `course3`。

---

## 11. 位图（Bitmap）

- `SETBIT dianzan 0 1`  
  注释：将 `dianzan` 的第 `0` 位设置为 `1`（表示点赞）。

- `SETBIT dianzan 1 0`  
  注释：将 `dianzan` 的第 `1` 位设置为 `0`（表示未点赞）。

- `GETBIT dianzan 0`  
  注释：读取 `dianzan` 的第 `0` 位值（`1` 表示已点赞）。

- `GETBIT dianzan 1`  
  注释：读取 `dianzan` 的第 `1` 位值（`0` 表示未点赞）。

- `SET dianzan "\xF0"`  
  注释：直接设置 `dianzan` 的二进制值（演示用）。

- `BITCOUNT dianzan`  
  注释：统计 `dianzan` 中值为 `1` 的位数量（点赞总数）。

- `BITPOS dianzan 0`  
  注释：返回 `dianzan` 中第一个值为 `0` 的位位置（未点赞的第一个用户）。  

- `BITPOS dianzan 1`  
  注释：返回 `dianzan` 中第一个值为 `1` 的位位置（第一个点赞的用户）。

---

## 12. 位域（BitField）

- `BITFIELD player1 SET u8 #0 100`  
  注释：在 `player1` 的位域中，从第 `0` 位开始设置一个无符号 8 位整数值为 `100`。

- `BITFIELD player1 GET u8 #0`  
  注释：从 `player1` 的位域中获取从第 `0` 位开始的一个无符号 8 位整数值。

- `BITFIELD player1 SET u32 #0 10`  
  注释：在 `player1` 的位域中，从第 `0` 位开始设置一个无符号 32 位整数值为 `10`。

- `BITFIELD player1 GET u32 #0`  
  注释：从 `player1` 的位域中获取从第 `0` 位开始的一个无符号 32 位整数值。

说明：`u8`、`u32` 等类型表示不同位宽；如果操作位区间重叠会互相覆盖，不重叠就可以存不同值。

---

## 13. 事务（Transaction）

事务特性说明：
- `MULTI` 到 `EXEC` 之间的命令会进入队列，暂不立即执行。
- 执行 `EXEC` 后，队列中的命令按顺序依次执行。
- 语法错误会导致事务在 `EXEC` 前失败；运行时错误通常不影响队列中其他命令继续执行。

- `MULTI`  
  注释：开启事务模式。

- `SET k1 v1`  
  注释：事务中的第 1 条命令示例。

- `SET k2 v2`  
  注释：事务中的第 2 条命令示例。

- `EXEC`  
  注释：提交并执行事务队列中的所有命令。

- `DISCARD`  
  注释：取消事务并清空当前事务队列。

---

## 14. 持久化

持久化方式：
- `AOF`（Append Only File）：每次写操作记录日志，重启时通过重放日志恢复数据。
- `RDB`（Redis DataBase）：按策略生成数据快照，重启时通过加载快照恢复数据。

- `SAVE`  
  注释：同步执行 RDB 持久化，会阻塞 Redis 主线程，生产环境慎用。

- `BGSAVE`  
  注释：后台异步执行 RDB 持久化，不阻塞主线程。

- `LASTSAVE`  
  注释：查看最近一次成功执行持久化的时间戳。

- `BGREWRITEAOF`  
  注释：后台重写 AOF 文件，压缩体积并提升重放效率。

- `CONFIG GET save`  
  注释：查看当前 RDB 自动保存（`save`）配置。

- `CONFIG SET save "900 1 300 10 60 10000"`  
  注释：设置 RDB 自动保存策略（示例：900 秒 1 次变更，300 秒 10 次，60 秒 10000 次）。

配置文件示例：
- `save 900 1`
- `save 300 10`
- `save 60 10000`
- `appendonly yes`


---

## 15. 主从复制（Replication）

说明：主节点负责写操作，从节点负责读操作。主节点会异步把写命令同步到从节点，从节点回放命令以保持数据一致。

从节点配置方式：
- 命令行临时配置（重启后失效）。
- 修改配置文件（推荐，重启后仍生效）。

`redis.conf` 示例：

- `pidfile /var/run/redis_6380.pid`  
  注释：指定从节点的 PID 文件。

- `port 6380`  
  注释：指定从节点监听端口。

- `dbfilename dump_6380.rdb`  
  注释：指定从节点的 RDB 文件名。

- `replicaof 127.0.0.1 6379`  
  注释：指定主节点地址和端口，表示当前实例是 `127.0.0.1:6379` 的从节点。

- `:%s/6380/6381/g`  
  注释：在 `vim` 中快速替换端口号，批量把 `6380` 改为 `6381`。

---

## 16. 哨兵模式（Sentinel）

核心能力：
- 监控：持续监控主从节点状态。
- 通知：主节点异常时发送告警。
- 自动故障转移：将某个从节点提升为新主节点，并让其他从节点重新指向它。

配置示例：

- `vim sentinel.conf`  
  注释：编辑哨兵配置文件。

- `sentinel monitor master 127.0.0.1 6379 1`  
  注释：监控名为 `master` 的主节点；最后的 `1` 是法定票数（quorum）。

故障转移示例：若 `6379` 下线，哨兵可自动将 `6380` 提升为主节点，并让 `6381` 复制 `6380`。
