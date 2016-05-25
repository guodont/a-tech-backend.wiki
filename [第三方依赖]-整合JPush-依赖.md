在build.sbt 中添加如下配置
```
libraryDependencies ++= Seq(
  "cn.jpush.api" % "jpush-client" % "3.2.9"
)

resolvers ++= Seq(
  "Primefaces" at "http://mvnrepository.com"
  //  "local-repo" at "http://127.0.0.1:8080/nexus/content/groups/public"
)

```