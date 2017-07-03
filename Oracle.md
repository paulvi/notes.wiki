# Oracle DB

## Installing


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