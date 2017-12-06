
    mvn sonar:sonar -s settings.xml -DsonarRunner.dumpToFile=analysis.properties

# Sonar

{{>toc}}

With Maven https://docs.sonarqube.org/display/SCAN/Analyzing+with+SonarQube+Scanner+for+Maven  
Examples https://github.com/SonarSource/sonar-examples  
Eclipse plugin http://www.sonarlint.org/eclipse/index.html  

## Analyzing

- for Maven `mvn sonar:sonar`  
https://docs.sonarqube.org/display/SCAN/Analyzing+with+SonarQube+Scanner+for+Maven

or 

- https://docs.sonarqube.org/display/SCAN/Analyzing+with+SonarQube+Scanner


## Installing 5.6 LTS

- https://docs.sonarqube.org/display/SONARQUBE56
- https://docs.sonarqube.org/display/SONARQUBE56/Requirements
- https://docs.sonarqube.org/display/SONARQUBE56/Installing+the+Server

## Installing Sonar on Ubuntu 14.04 LTS with PostgrSQL 

### Java 8

- OpenJDK: https://askubuntu.com/questions/464755/how-to-install-openjdk-8-on-14-04-lts

`sudo apt-get install openjdk-8-jdk`
to set the default JDK
`sudo update-alternatives --config java`

- Oracle JDK: https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html

or 

use [Webup8 Oracle Java8 Installer][2]

    sudo add-apt-repository ppa:webupd8team/java -y
    sudo apt-get update
    sudo apt-get install oracle-java8-installer

To automatically set up the Java 8 environment variables

    sudo apt-get install oracle-java8-set-default

  [2]: http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html

### Database PostgreSQL

TODO Must be configured to use UTF8 charset

`apt list --installed`

> PostgreSQL is available in all Ubuntu versions by default.
https://www.postgresql.org/download/linux/ubuntu/

Create the file `/etc/apt/sources.list.d/pgdg.list`, and add a line for the repository
`deb http://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main`
```
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get update
apt-get install postgresql-9.5 
```

```
service --status-all

/etc/init.d/postgresql status
> 9.5/main (port 5432): online


$ su - postgres
$ createdb sonarqube
$ psql -s sonarqube


># CREATE USER sonarqube PASSWORD 'RXdSonarqube';
># GRANT ALL PRIVILEGES ON DATABASE sonarqube TO sonarqube;
```

https://docs.sonarqube.org/display/SONARQUBE56/Installing+the+Server

Edit `%SONAR%/conf/sonar.properties`:  
sonar.jdbc.username=sonarqube
sonar.jdbc.password=RXdSonarqube
sonar.jdbc.url=jdbc:postgresql://localhost/sonarqube

sonar.web.port=80


Start
`bin/linux-x86-64/sonar.sh`

#### Open ports 80, 5432 in firewall

`/sbin/iptables -I INPUT -p tcp --dport 80 -j ACCEPT` 
`/sbin/iptables -I INPUT -p tcp --dport 5432 -j ACCEPT` 
`/etc/init.d/iptables save` 
`service iptables restart`

### Starting

    ./bin/linux-x86-64/sonar.sh start

# TODO configure as service

see https://www.howtoforge.com/tutorial/how-to-install-sonarqube-on-ubuntu-1604/

create a systemd service file for SonarQube.

    sudo nano /etc/systemd/system/sonar.service

Add the following lines:

```
[Unit]
Description=SonarQube service
After=syslog.target network.target

[Service]
Type=forking

ExecStart=/opt/sonar/bin/linux-x86-64/sonar.sh start
ExecStop=/opt/sonar/bin/linux-x86-64/sonar.sh stop

User=root
Group=root
Restart=always

[Install]
WantedBy=multi-user.target
```

Save the file when you are finished, then start the SonarQube service and enable it to start at boot with the following command:

    sudo systemctl start sonar
    sudo systemctl enable sonar

SonarQube process take some time to finish for creating database and populating data. You can check the status of SonarQube with the following command:

    sudo systemctl status sonar

You can also monitor the process by looking into the contents of `/opt/sonar/logs/sonar.log` file

# Securing

From https://docs.sonarqube.org/display/SONAR/Security
installing https://docs.sonarqube.org/display/PLUG/LDAP+Plugin

1. Configure the LDAP plugin by editing the `SONARQUBE_HOME/conf/sonar.properties` file

```
#------------------------------
# LDAP plugin
sonar.security.realm=LDAP
ldap.url=ldap://10.200.10.1:389
ldap.bindDn=CN=sonar,OU=User,OU=SZ,DC=xiongdi,DC=local
ldap.user.baseDn=OU=User,OU=SZ,DC=xiongdi,DC=local
```

## Notes

### Installing Sonar native packages FAILS

- https://docs.sonarqube.org/display/SONARQUBE56/Installing+the+Server -> http://sonar-pkg.sourceforge.net/  


For Ubuntu

Add the following entry in your `/etc/apt/sources.list` file :

    deb http://downloads.sourceforge.net/project/sonar-pkg/deb binary/

Update your local package index and install Sonar:

    sudo apt-get update
    sudo apt-get install sonar

=> this failed over slow Internet

> E: Failed to fetch http://downloads.sourceforge.net/project/sonar-pkg/deb/binary/sonar_6.4_all.deb  Operation too slow. Less than 10 bytes/sec transferred the last 120 seconds
