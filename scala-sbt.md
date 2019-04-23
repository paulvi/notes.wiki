## %% vs %

https://www.scala-sbt.org/1.x/docs/Library-Dependencies.html#Getting+the+right+Scala+version+with

However did not work for sbt 1.2.8

```sbt
libraryDependencies ++= Seq(
  "org.apache.spark" % "spark-core_2.11" % "2.4.1"
)
```

org.apache.spark#spark-core_2.11_2.12;2.4.1: not found


## Configure Nexus

1) For 1 project add into `build.sbt`:  
(from https://help.sonatype.com/repomanager2/maven-and-other-build-tools/sbt  
and https://help.sonatype.com/repomanager3/maven-repositories#MavenRepositories-SBT)

```
resolvers += "Nexus" at "http://localhost:8081/nexus/content/groups/public/"
```

2) For all

from https://stackoverflow.com/questions/4348805/how-to-access-a-secured-nexus-with-sbt

```
[repositories]
  local
  nexus-maven-proxy: http://192.168.4.98:8081/repository/maven-public/
``` 

Other(not checked), mentions `sbt.boot.properties`
- https://allinonescript.com/questions/3770125/how-do-i-get-sbt-to-use-a-local-maven-proxy-repository-nexus