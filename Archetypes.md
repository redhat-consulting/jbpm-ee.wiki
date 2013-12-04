In order to deploy the archetypes, please make sure to complete these prerequisites.

* Install and configure a database.
    * Read: [Databases](https://github.com/redhat-consulting/jbpm-ee/wiki/Databases)

* Determine your appropriate jBPM-EE Setup.  
    * Read: [Integration Patterns](https://github.com/redhat-consulting/jbpm-ee/wiki/Integration-Patterns)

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

