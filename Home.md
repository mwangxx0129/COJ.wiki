Welcome to the COJ wiki!
week2
Outline
# Week2 Theory

- Restful API

- NoSQL

- MongoDB

- Redis

- WebSocket



### NOSQL

- 三种NoSQL的取舍是啥？什么application应该选什么样的
Distributed System Cassandra

- Dynamic Schema
SQL change Schema, too much cost

- SQL or NOSQL
big data
change schema
对数据查找，是否单一
E.g. 多种查询，根据各种方式 SQL
     单一方式， NoSQL

- 如果是图片或者视频、音频是不是就直接存在文件系统里？

- vertical scale和horizontal scale是什么意思

### MongoDB
Collections --- table
Document    --- row

Reduce Fragments
Padding 2% mongdo DB beginning -> 2 ^ n

工程中 该机器只做 数据库


Reduce Fragment by update
BSON
9999 -> 20000

avoid crash
use Joural(log)

- 面试会问到Mongodb背后的原理吗 就是刚刚说的性能提升
 Configuration

### Redis
- Basic Operation
list push right push

Single-threaded, event loop


### LinkedList 起源
磁盘碎片

### Cache
CPU MM Disk
CPU Cache MM
APP Cache DB
APP DB GlobalSource

1. Everywhere
2. not reliable
3. Cache is fast
4. Expensive & small

LRU LFU

Pre-load 根据逻辑

Message broker


### WebSocket
HTTP vs WebSocket

http mock socket: ping server 1ms



