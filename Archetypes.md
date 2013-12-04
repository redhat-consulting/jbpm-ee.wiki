In order to successfully deploy the archetypes, please make sure to successfully complete these prerequisites.
Install MySQL or another supported database server with 2 phase commit support (Oracle DB 10/11g, DB2 v7.x, Mysql 5.5+, and MS SQL Server 2007 are supported out of the box) on your workstation.

* Create two database schemas for jBPM: jbpm & jbpm-timers
* Create a database user/schema with administrative privileges 
  * The example configuration use: jbpm with password: jbpm
  * Examples: https://github.com/redhat-consulting/jbpm-ee/tree/master/jbpm-ee-services/jbpm-ee-services-base/resources

* Deploy your datasources and JMS queues to JBoss to tie the jBPM-EE services to the installed database.
  * This is done by copying the the following configurations to your JBoss EAP 6.1 standalone/deployments folder:
    * jbpm-ee-ds.xml
    * jbpm-ee-jms.xml
    * jbpm-ee-timer-ds.xml

* Determine your appropriate jBPM-EE Setup.  
    * Read: https://github.com/redhat-consulting/jbpm-ee/wiki/Integration-Patterns

* If you are running "collocated" or "remote", you will install the jBPM-EE services to your JBoss EAP instance as a WAR file.
    * jBPM-EE Services are already setup for Oracle, MySQL, DB2, Postgres, and MS SQL Server.  Just grab the appropriate preconfigured WAR: 
      * jbpm-ee-services/jbpm-ee-services-mysql