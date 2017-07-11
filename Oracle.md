# Oracle DB

http://docs.oracle.com/en/database/

[Oracle Database Editions](https://docs.oracle.com/cd/B28359_01/license.111/b28287/editions.htm#DBLIC109)

[11gR2 OS requirements](https://docs.oracle.com/cd/E11882_01/relnotes.112/e23558/toc.htm#CHDFHIEA)  
RHEL 6.x and RHEL 7.x are officially supported.

[RHEL versions](https://en.wikipedia.org/wiki/Red_Hat_Enterprise_Linux#RHEL_6)  
6.6, also termed Update 6, 13 October 2014 (kernel 2.6.32-504)

[Oracle DB version and release dates](https://en.wikipedia.org/wiki/Oracle_Database#Releases_and_versions)  
Oracle Database 11g Release 2: 11.2.0.1–11.2.0.4 (patchset as of August 2013)

## Download 11g R2

http://www.oracle.com/technetwork/database/enterprise-edition/downloads/112010-linuxsoft-085393.html  
 	Download 	linux_11gR2_database_1of2.zip (1,285,396,902 bytes) (cksum - 2237015228)
  	Download 	linux_11gR2_database_2of2.zip (995,359,177 bytes) (cksum - 2649514514)


## Installing

[Oracle Database Online Documentation 11g Release 2 (11.2)](http://docs.oracle.com/cd/E11882_01/nav/portal_11.htm)

[Operating system requirements](http://docs.oracle.com/cd/E11882_01/install.112/e24322/pre_install.htm#LACLI1249)

[Introducing the `oracle-rdbms-server-12cR1-preinstall` and `oracle-rdbms-server-11gR2-preinstall` RPM for Oracle Linux](http://www.oracle.com/technetwork/articles/servers-storage-admin/ginnydbinstallonlinux-488779.html)

### Ubuntu

https://askubuntu.com/questions/566734/how-to-install-oracle-11gr2-on-ubuntu-14-04

### Dev images

Developers VM images  
http://www.oracle.com/technetwork/community/developer-vm/index.html =>  
MySQL and Oracle Enterprise Manager Developer VM  
http://www.oracle.com/technetwork/community/developer-vm/mysql-oem-vm-2355166.html

## SQL

http://www.oracle.com/webfolder/technetwork/tutorials/obe/db/12c/r1/odb_quickstart/odb_quick_start.html

```sql
CREATE USER online_shoppe IDENTIFIED BY online;

GRANT CREATE SESSION to online_shoppe;
GRANT CREATE TABLE to online_shoppe;
GRANT UNLIMITED TABLESPACE to online_shoppe;
GRANT SELECT ANY TABLE to online_shoppe;
GRANT UPDATE ANY TABLE to online_shoppe;
GRANT INSERT ANY TABLE to online_shoppe;
GRANT DROP ANY TABLE to online_shoppe;

```