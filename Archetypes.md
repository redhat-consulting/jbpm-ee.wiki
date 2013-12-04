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
    * Create a project based on a the maven archetype **jbpm-ee-remote-archetype**, by typing **mvn archetype:generate** and following the directions, then choosing the **jbpm-ee-remote-archetype** from the list of available ones. This will create a directory structure similar to
<pre>
    remoteApp/
    |____
    | |____custom-application-remote
    | | |____pom.xml
    | | |____src
    | | | |____main
    | | | | |____java
    | | | | | |____my
    | | | | | | |____test
    | | | | | | | |____BaseEJBTest.java
    | | | | | | | |____BaseTest.java
    | | | | | | | |____EJBRemoteTest.java
    | | | | | | | |____exception
    | | | | | | | | |____TestRuntimeException.java
    | | | | | | | |____RestTest.java
    | | | | | | | |____SoapTest.java
    | |____pom.xml
</pre>
    * issue a **mvn clean install** on the application, this will create a war file called **custom-application-remote.war** in custom-application-remote/target
    * deploy this application to JBoss AS 7/EAP 6

* If you are running "embedded", create a project based on a the maven archetype **jbpm-ee-embedded-archetype**, by typing
    <pre>
    mvn archetype:generate \
    -DgroupId=com.mycompany.app \
    -DartifactId=embeddedApp \
    -DarchetypeArtifactId=jbpm-ee-embedded-archetype \
    -DarchetypeGroupId=org.jbpm.jbpm-ee \
    -DdbType=mysql
    </pre>
    * Please change the groupId and artifactId parameters to your desired name
    * Please note that if the dbType parameter is not provided, its value defaults to mysql, other possible values for designating your database's vendor are oracle, db2, and sqlserver at this time. 
    *  This will create a directory structure similar to
<pre>
embeddedApp/
|____custom-application-local
| |____pom.xml
| |____src
| | |____main
| | | |____java
| | | | |____com
| | | | | |____mycompany
| | | | | | |____app
| | | | | | | |____BaseEJBTest.java
| | | | | | | |____BaseTest.java
| | | | | | | |____EJBLocalTest.java
| | | | | | | |____exception
| | | | | | | | |____TestRuntimeException.java
|____custom-application-local-ear
| |____pom.xml
|____pom.xml
</pre>
    * issue a **mvn clean install** on the application, this will create an ear file called **custom-application-local.ear** in custom-application-local-ear/target.
    * deploy this application to JBoss AS 7/EAP 6