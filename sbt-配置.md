安装目录的 conf 下的 `sbtconfig.txt` 是 sbt 的主要配置文件：

```
# Set the java args to high

-Xmx1024M

-XX:MaxPermSize=512m

-XX:ReservedCodeCacheSize=256m

-Dsbt.log.format=true

-Dsbt.override.build.repos=true

-Dsbt.ivy.home=D:/softbase/sbt/local
-Dsbt.global.base=D:/softbase/sbt/base
-Dsbt.repository.config=D:/softbase/sbt/repo.properties
```

其中 `-Dsbt.ivy.home` 是本地仓库目录，`-Dsbt.global.base` 是全局配置和插件目录，`-Dsbt.repository.config` 是源的配置目录。

