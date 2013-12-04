In order to deploy the archetypes, please make sure to complete these prerequisites.

* Install and configure a database.
    * Read: [Databases](https://github.com/redhat-consulting/jbpm-ee/wiki/Databases)

* Determine your appropriate jBPM-EE Setup.  
    * Read: [Integration Patterns](https://github.com/redhat-consulting/jbpm-ee/wiki/Integration-Patterns)

##Embedded##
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
    |____embeddedApp
    | |____pom.xml
    | |____resources
    | | |____jbpm-ee-ds.xml
    | | |____jbpm-ee-jms.xml
    | | |____jbpm-ee-timer-ds.xml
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
    |____embeddedApp-ear
    | |____pom.xml
    |____pom.xml
    </pre>
    * issue a **mvn clean install** on the application, this will create an ear file called **embeddedApp.ear** in embeddedApp-ear/target.
    * deploy the *.xml files in the resources to JBoss AS 7/EAP 6
    * deploy this application to JBoss AS 7/EAP 6

##Collocated and Remote-Standalone##

* If you are running "collocated" or "remote", you will install the jBPM-EE services to your JBoss EAP instance as a WAR file.
    * jBPM-EE Services are already setup for Oracle, MySQL, DB2, Postgres, and MS SQL Server.  Just grab the appropriate preconfigured WAR: 
      * jbpm-ee-services/jbpm-ee-services-mysql
    * Create a project based on a the maven archetype **jbpm-ee-remote-archetype**, by typing 

    <pre>
    mvn archetype:generate \
    -DgroupId=com.mycompany.app \
    -DartifactId=remoteApp \
    -DarchetypeArtifactId=jbpm-ee-remote-archetype \
    -DarchetypeGroupId=org.jbpm.jbpm-ee \
    </pre>
 This will create a directory structure similar to
    <pre>
    remoteApp/
    |____pom.xml
    |____remoteApp
    | |____pom.xml
    | |____resources
    | | |____jbpm-ee-ds.xml
    | | |____jbpm-ee-jms.xml
    | | |____jbpm-ee-timer-ds.xml
    | |____src
    | | |____main
    | | | |____java
    | | | | |____com
    | | | | | |____mycompany
    | | | | | | |____app
    | | | | | | | |____BaseEJBTest.java
    | | | | | | | |____BaseTest.java
    | | | | | | | |____EJBRemoteTest.java
    | | | | | | | |____exception
    | | | | | | | | |____TestRuntimeException.java
    | | | | | | | |____RestTest.java
    | | | | | | | |____SoapTest.java
    </pre>

    * issue a **mvn clean install** on the application, this will create a war file called **remoteApp.war** in remoteApp/target
    * deploy the *.xml files in the resources to JBoss AS 7/EAP 6
    * deploy this application to JBoss AS 7/EAP 6

