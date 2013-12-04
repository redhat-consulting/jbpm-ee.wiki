##Integration Patterns##

The following patterns can be used when integrating jBPM-EE with your application.  With each of these patterns, the methods available remain consistent.  Whether the jBPM services are embedded, collocated, or remote, the team can quickly get started without having to learn new APIs or develop new techniques for integration.  This decreases the development cycles to development team and promotes more consistent and repeatable design and implementations.


### Embedded Mode
jBPM-EE can be embedded with your application as a single deployable by leveraging Enterprise Archives (EAR) format.  This approach is preferred when integrating with jBPM.  When leveraging this approach, your application can take advantage of `@EJB` and `@Inject` annotations to integrate the jBPM services into your application!

[[images/deployment-architecture/embedded.png|height=400px|align=center]]

**Why is embedded mode the preferred method of integration?**
* Because the jBPM-EE services are contained within the same deployable as your application, this approach does not require Java serialization, which makes it the fastest approach.
* The jBPM-EE services all leverage `@Required` [EJB Transaction annotations](http://docs.oracle.com/javaee/6/api/javax/ejb/TransactionAttributeType.html).
  * This ensures that the jBPM-EE services are executed within a transaction.
  * As long as your application starts and leverages JTA transactions, the jBPM-EE Services will coordinate their transactions with your existing JTA transaction.
* Leveraging embedded mode allows the developers to easily inject the jBPM-EE services as Local EJBs by leveraging the `@EJB` and `@Inject` annotations.
  * Because these are local EJBs, no JNDI location is required.  Just inject and enjoy!
```java
@EJB
private AsyncCommandExecutorLocal asyncCommandExecutorService;
@EJB
private ProcessServiceLocal processService;
@EJB
private TaskServiceLocal taskService;
@EJB
private WorkItemServiceLocal workItemService;
@EJB
private RuleServiceLocal ruleService;
```

* Create a project based on a the maven archetype **jbpm-ee-embedded-archetype**, by typing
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


