启动

登陆

```
mongo --host ip --port xx
```

查看数据库容量

```
show dbs  // 列出所有数据库及其容量

db.stats()             // byte 单位
db.stats(1024)         // KB 单位
db.stats(1024 * 1024)  // MB 单位
```