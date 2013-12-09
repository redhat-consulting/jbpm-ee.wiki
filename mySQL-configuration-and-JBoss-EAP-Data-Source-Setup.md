Log in to mysql as the  root user, and execute the statements below.
```sql
-- create jbpm user with password jbpm
CREATE USER 'jbpm'@'localhost' IDENTIFIED BY 'jbpm';
-- create jbpm database
create database jbpm;
-- create `jbpm-timers` database
create database `jbpm-timers`;
-- grant all privileges on jbpm-timers and jbpm to jbpm user on localhost
GRANT ALL ON jbpm.* TO 'jbpm'@'localhost';
GRANT ALL ON `jbpm-timers`.* TO 'jbpm'@'localhost';
-- flush privileges
flush privileges;
exit;
```
test connection from command line
mysql -u jbpm -p jbpm

Download and import quartz ddl into jbpm-timers
[Download quartz v. 1.8.6](http://quartz-scheduler.org/downloads)

mysql -u jbpm -p jbpm-timers < quartz/docs/dbTables/tables_mysql.sql

If you completed all the tasks so for, you should have a mysql user 'jbpm' with password 'jbpm' and two databases, jbpm, and `jbpm-timers`, and the jbpm user will have administrative access to the two databases. The last statement imports the database objects that quartz needs to work properly.


download Jboss EAP 6
Create mysql driver module
add mysql driver configuration to standalone-full.xml
make sure netty is a global module for java:ee:1.1
start the server
deploy datasource.xml files into standalone/deployments