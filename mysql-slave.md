## Mysql主从同步配置（8.4.0）

### 1、主库master修改:
+ 1.1 修改mysql配置并重启服务
```sql
[mysqld] #[mysqld]在羡慕添加
# mysqld服务ID,保证集群中唯一标记。取值范围： 1 - 232
server-id=1
# 启动二进制日志及位置
log-bin=mysql-bin                  
```
+ 1.2 启动mysql服务
```bach
sudo service mysqld restart
```
+ 1.3 创建用户并授权
```mysql
mysql -uroot  -p -P(端口)
```
```mysql
create user 'slave'@'%' identified by '123456';
grant replication slave on *.* to 'slave'@'%';
flush privileges;
```
+ 1.4 记录二进制文件名和位置
```mysql
show binary log status;
+------------------+----------+--------------+------------------+------------------+
| Log_name         | File_size | Binlog_Do_Db | Binlog_Ignore_Db | Executed_Gtid_set|
+------------------+----------+--------------+------------------+------------------+
| mysql-bin.000001 |   392 |              |                  |                  |
+------------------+----------+--------------+------------------+------------------+
1 row in set (0.00 sec)
```

### 2、从数据库slave修改
+ 2.1 修改从库且重启服务
```bash
vim /etc/my.cnf
[mysqld] #[mysqld]在羡慕添加
# mysqld服务ID,保证集群中唯一标记。取值范围： 1 - 232
server-id=2
```
+ 2.2 启动mysql服务
```bach
sudo service mysqld restart
```

### 3、 登录从库数据库建立主从关系
```mysql
change replication source to
source_host='192.168.1.1',
source_user='henry',
source_password="xxxx",
source_port=3306,
source_log_file='mysql-bin.000001',
source_log_pos=392,
get_source_public_key=1;
```
+ 3.1 启动slave同步进程
```mysql
start replica;
# 重新设置主从关系
# reset  replica all;
show replica status \G;
```
+ 3.2 查看同步状态主要查看主要观察这儿两个字段
```mysql
Replica_IO_Running: Yes
Replica_SQL_Running: Yes
```
### 4、主从同步验证
+ 4.1、正常同步验证，创建一个数据库，表，添加数据
```mysql
# master建立一个新库
create database test01;
# slave观察
show databases;
```
+ 4.1、停止从库同步
```mysql
stop replica;
# 再观察主从同步：从库停止同步后，主库创建库，无法同步，从库启动同步进程后，未同步的库会自动同步
start replica;
show databases;
```