## Nexus OSS for docker

https://vitalflux.com/nexus-repository-docker-registry-windows/  
https://help.sonatype.com/repomanager3/private-registry-for-docker  

https://github.com/TerrenceMiao/nexus/wiki/Setup-Docker-Private-Registry-in-Nexus-Repository-OSS-3.0.0  


## Other

compare https://binary-repositories-comparison.github.io/

Nexus in installed within
https://github.com/rgl/nexus-vagrant/blob/master/provision/provision-nexus.sh

Primitive install (as root) but with nginx configured http://www.cnblogs.com/dennisit/p/4546307.html

# Nexus

## Installing Nexus

	pscp nexus-3.3.0-01-unix.tar.gz root@192.168.4.98:/opt/nexus

https://books.sonatype.com/nexus-book/reference3/install.html
One Linux to
	/opt/nexus
tar xvzf nexus-3.3.0-01-unix.tar.gz

run from bin folder
	./nexus run	
	

By default any IP address and port 8081 are used. 	
The repository manager installation includes an administrative user with full access. Its username is admin and the password is admin123

from "How to open a port in the firewall on CentOS or RHEL" http://www.tuicool.com/articles/JNZzAr
Open a Port on CentOS/RHEL 6
	$ sudo iptables -I INPUT -p tcp -m tcp --dport 8081 -j ACCEPT
	$ sudo service iptables save

### (2.6.1.) Setting up as a Service on Linux	

TODO eventhough nexus user is created, the service is run as root user, because it is not known exactly for all files what permission should be applied

https://books.sonatype.com/nexus-book/reference3/install.html#configure-service

As root: add Simbolic link and user:

	ln -s /opt/nexus/nexus-3.3.0-01 /opt/nexus/nexus
	
	useradd nexus	

Login as nexus user	

Edit /home/nexus/.bashrc

	NEXUS_HOME="/opt/nexus/nexus"
	
In bin/nexus.rc

run_as_user="nexus"

As root

sudo ln -s /opt/nexus/nexus/bin/nexus /etc/init.d/nexus

cd /etc/init.d
sudo chkconfig --add nexus
sudo chkconfig --levels 345 nexus on

As nexus user:

service nexus start

tail -f /opt/nexus/sonatype-work/nexus3/log/nexus.log

#### For service as root user 

Edit /root/.bashrc 
		
	export NEXUS_HOME="/opt/nexus/nexus"

In bin/nexus.rc

run_as_user="root"

## Maven

1. Download from http://maven.apache.org/download.html 
2. unpack Maven into a folder, e.g. F:\Progs\Maven\apache-maven-3.5.0
3. configure environment variables
	JAVA_HOME e.g. C:\Program Files\Java\jdk1.8.0_121
	MAVEN_HOME e.g. F:\Progs\Maven\apache-maven-3.5.0
	Path=Path;%JAVA_HOME%\bin;%MAVEN_HOME%\bin;
4. Put standard settings.xml into "user home"/.m2/ folder
5. To check, run in commind line 
	mvn -v
	mvn what-are-goals
For first time usage, maven needs to download a lot (all its plugins)
With step 4 first time will take ~10 minutes, otherwise (downloading from Internet) up to an hour.
6. To build any project `mvn package` (or `mvn install` for multi-module project)
	
###	settings.xml notes
	<mirrors>
		<mirror>
		  <id>public</id>
		  <mirrorOf>*</mirrorOf>
		  <url>http://192.168.4.98:8081/repository/maven-public/</url>
		</mirror>
	</mirrors>

Remark: For Nexus2 it was https://nexusserver/nexus/content/groups/public  

Our Nexus is at http://192.168.4.98:8081/

## Deploying to Nexus

To share code, that is not under the same version control


Update pom.xml

```
<distributionManagement>
    ...
    <repository>
      <id>deploymentRepo</id>
      <name>Internal Releases</name>
      <url>http://192.168.4.98:8081/repository/maven-releases/</url>
    </repository>
    ...
</distributionManagement>
```

(was `http://nexusserver:8081/nexus/content/repositories/releases` in Nexus 2)

Then for maven ~/.m2/settings.xml add (this is default deployment user in Nexus)

```
<server>
  <id>deploymentRepo</id>
  <username>deployment</username>
  <password>deployment123</password>
</server>
```

then `mvn deploy`

See https://stackoverflow.com/questions/6950346/infrastructure-with-maven-jenkins-nexus, 
https://github.com/sonatype/nexus-book-examples/issues/22

