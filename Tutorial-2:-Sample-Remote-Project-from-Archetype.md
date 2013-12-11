[Watch the Video](http://www.youtube.com/watch?v=ibfZAdXCzcE)

The jbpm-ee project comes with preconfigured sample projects, that can be deployed to the configured application server. This tutorial will guide you through deploying datasources, the database specific jbpm-ee-services.war, and the remote client sample into JBoss EAP 6.

###Prerequisites###
* mysql and JBoss EAP 6 configuration from [Tutorial 1](https://github.com/redhat-consulting/jbpm-ee/wiki/Tutorial-1:-mySQL-configuration-and-JBoss-EAP-Data-Source-Setup)
* [jbpm-ee v.1.0.0](https://github.com/redhat-consulting/jbpm-ee/archive/1.0.0.zip)
* [maven](http://maven.apache.org/guides/) - All jBPM-EE projects utilize Apache Maven for compilation and dependency management. Red Hat recommends using Maven for all client application development to simplify dependency management. 


###Build and Deploy Applications###
The jbpm-ee framework uses maven for build and dependency management. To build and deploy the framework and the remote application you need to unzip [jbpm-ee v.1.0.0](https://github.com/redhat-consulting/jbpm-ee/archive/1.0.0.zip), then from your terminal

```
$ cd jbpm-ee-1.0.0
$ mvn clean install -DskipTests=true 
```
This will build all the necessary artifacts and archetypes and the end of the process shows the outcome of the build similar to 
```
[INFO] JBPM EE Parent POM ................................ SUCCESS [0.183s]
[INFO] jbpm-ee-client .................................... SUCCESS [0.006s]
[INFO] jbpm-ee-client-common ............................. SUCCESS [2.599s]
[INFO] jbpm-ee-client-local .............................. SUCCESS [0.322s]
[INFO] jBPM Client Remote Common ......................... SUCCESS [0.805s]
[INFO] jbpm-ee-client-remote ............................. SUCCESS [0.428s]
[INFO] jBPM Web Service Client ........................... SUCCESS [0.652s]
[INFO] jbpm-ee-services .................................. SUCCESS [0.006s]
[INFO] jbpm-ee-services-base ............................. SUCCESS [4.193s]
[INFO] jbpm-ee-services-mysql ............................ SUCCESS [3.756s]
[INFO] jbpm-ee-services-oracle ........................... SUCCESS [2.913s]
[INFO] jbpm-ee-services-db2 .............................. SUCCESS [2.930s]
[INFO] jbpm-ee-services-sqlserver ........................ SUCCESS [2.755s]
[INFO] jbpm-ee-services-postgres ......................... SUCCESS [2.734s]
[INFO] jbpm-ee-samples ................................... SUCCESS [0.005s]
[INFO] jbpm-ee-kjar-sample ............................... SUCCESS [0.398s]
[INFO] jBPM EE Embedded Mode ............................. SUCCESS [0.004s]
[INFO] custom-application-local .......................... SUCCESS [0.436s]
[INFO] custom-application-local-ear ...................... SUCCESS [3.474s]
[INFO] jbpm-ee-remote-sample ............................. SUCCESS [0.004s]
[INFO] Example Custom Application for Remote Integration . SUCCESS [0.916s]
[INFO] jbpm-ee-archetypes ................................ SUCCESS [0.004s]
[INFO] jbpm-ee-remote-archetype .......................... SUCCESS [0.454s]
[INFO] jbpm-ee-embedded-archetype ........................ SUCCESS [0.044s]
[INFO] jbpm-ee-kjar-archetype ............................ SUCCESS [0.039s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
```

For the remote project we need to deploy 3 datasource XML files and 1 artifact:
* jbpm-ee-1.0.0/jbpm-ee-services/jbpm-ee-services-base/resources/jbpm-ee-ds.xml
* jbpm-ee-1.0.0/jbpm-ee-services/jbpm-ee-services-base/resources/jbpm-ee-jms.xml
* jbpm-ee-1.0.0/jbpm-ee-services/jbpm-ee-services-base/resources/jbpm-ee-timer-ds.xml
* jbpm-ee-1.0.0/jbpm-ee-services/jbpm-ee-services-mysql/target/jbpm-ee-services.war

Please copy the files to the standalone/deployments directory to register the datasources and deploy the framework.

###Create a Project with Standalone Maven Archetype###

The following section guides you through creating a custom project that provides the default structure and dependencies for creating a new application that conforms to the collocated and remote standalone modes. We accomplish this project templating by using Maven Archetypes. Read [Maven Archetype](http://maven.apache.org/guides/introduction/introduction-to-archetypes.html)

* If you are running "collocated" or "remote", you will install the jBPM-EE services to your JBoss EAP instance as a WAR file.
    * jBPM-EE Services are already setup for Oracle, MySQL, DB2, Postgres, and MS SQL Server.  Just grab the appropriate preconfigured WAR: 
      * jbpm-ee-services/jbpm-ee-services-mysql
    * Create a project based on a the maven archetype **jbpm-ee-remote-archetype**, by typing 

    ```
    mvn archetype:generate \
    -DgroupId=com.mycompany.app \
    -DartifactId=remoteApp \
    -DarchetypeArtifactId=jbpm-ee-remote-archetype \
    -DarchetypeGroupId=org.jbpm.jbpm-ee \
    ```
    
    or in JBoss Developer Studio/Eclipse, select **File** -> **New** -> **Project...** -> **Maven Project** and follow the screenshots
	
	[[https://github.com/redhat-consulting/jbpm-ee/wiki/images/remote/1_new_mvn_project.png|height=400px|align=center]]
	
	[[https://github.com/redhat-consulting/jbpm-ee/wiki/images/remote/2_use_default_wkspace.png|height=400px|align=center]]
	
	[[https://github.com/redhat-consulting/jbpm-ee/wiki/images/remote/3_chck_snpsht_jbpm-ee-remote.png|height=400px|align=center]]
	
	[[https://github.com/redhat-consulting/jbpm-ee/wiki/images/remote/4_customize_finish.png|height=400px|align=center]]
	
	[[https://github.com/redhat-consulting/jbpm-ee/wiki/images/remote/5_layout.png|height=400px|align=center]]

 This will create a directory structure similar to
    ```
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
    ```

    * Issue a **mvn clean install** on the application, this will create a war file called **remoteApp.war** in remoteApp/target
    * Deploy this application to JBoss AS 7/EAP 6
