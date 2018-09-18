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

统计信息

```
db.stats()

{
"raw": ...
"objects": 22239437,
"avgObjSize": 1488,
"dataSize": 33113070316,
"storageSize": 5751812096,
"numExtents": 0,
"indexes": 224,
"indexSize": 1151918080,
"fileSize": 0,
"extentFreeList": {
	"num": 0,
	"totalSize": 0
},
"ok": 1
}
```

其中 `avgObjSize` = `dataSize` / `objects`，容量单位为 B，`objects` 为数据库中 documents 总和。

查看某 document 的大小：

```
Object.bsonsize(db.document.findOne(...))
```
