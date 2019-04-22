
## Configure Nexus

from https://stackoverflow.com/questions/4348805/how-to-access-a-secured-nexus-with-sbt

```
[repositories]
  local
  nexus-maven-proxy: http://192.168.4.98:8081/repository/maven-public/
``` 

Other(not checked)
- https://allinonescript.com/questions/3770125/how-do-i-get-sbt-to-use-a-local-maven-proxy-repository-nexus