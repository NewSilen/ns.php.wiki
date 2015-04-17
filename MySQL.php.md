# MySQL.php
数据库操作类
## 创建连接
MySQLConnPool::getConn();
采用单例模式，一次执行只能创建一个连接。