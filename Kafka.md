列出所有 topic：

```
kafka-topics.sh --list --zookeeper ip:port
```

从指定主题消费：

```
kafka-console-consumer.sh --bootstrap-server ip:port --topic xx
```

* 默认 consumer 仅接受启动后的新消息，若要消费之前的消息，需加 `--from-beginning`；