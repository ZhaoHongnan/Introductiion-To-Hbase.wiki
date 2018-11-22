# 一、基础概念
## 1.Hbase
Hbase基于Apache Hadoop的应用，是谷歌Bigtable的开源实现，运行在HDFS文件系统之上。尤其适合于存储海量洗漱的数据。
## 2.表（table）
Hbase数据访问和存储通过表进行。数据存储在数据表中，没有数据类型，全部作为字节处理。数据表中的数据存储在HDFS文件系统中。
## 3.行（row）
rowkey是行的唯一标示，同样不具有数据类型，按照字典顺序排序，Hbase分表时按照行进行负载。在Hbase中按行加锁，因此单行操作具有事务性，多行操作不具有事务性。
## 4.列族（column family）
列族是列的集合的概念，一个列族包含有多个列。列族影响着Hbase中的物理存储，在表中每行数据即使部分列族没有数据仍会具有相同的列族，这点与列（column qualifier）不同，但是类似于mysql数据库中列。在定义表时，列族需要一起指定，之后不可以修改。
## 5.列（column qualifier）
列属于某一个列族中，不需要提起确定，在数据写入时可以动态增加，所以不同的行可以具有不同的列。
## 6.单元（cell）
Hbase中存储数据的最小单位。每个单元数据都具有一个写入时的时间戳，不同版本的值按照时间戳排序，这样最新版本的数据总可以先读到。单元中数据value被赋值之后可以由rowkey，列族，列和时间戳查询。
# 二、Master节点与Regionserver节点
### 1.Hbase采用与Mapreduce和HDFS相同的主从模式，一个master节点协调管理一个或多个regionserver。
### 2.master负责分片region到regionserver


