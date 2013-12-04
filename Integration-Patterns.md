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
To generate this project you can use the [jbpm-ee-embedded-archetype](https://github.com/redhat-consulting/jbpm-ee/wiki/Archetypes#embedded).


### Collocated-Standalone Mode
jBPM-EE can also be collocated within the same Java EE Application Server, but not deployed with your application.  This approach may be leveraged if there are several applications within the same server that need to share jBPM services, but are not able to be deployed together within the same Enterprise Archive (EAR).  Because the jBPM-EE Service WAR is a separate deployable from your Custom Application, Local EJBs are not possible since the application reside within separate classloaders.  Therefore, jBPM-EE leverages Remote @EJB 3.1.  

[[images/deployment-architecture/collocated.png|height=400px|align=center]]

**Why is collocated-standalone mode the next-best method of integration?**
* Because the jBPM-EE services are contained within the same server, there is no network-latency between the Custom Application and the jBPM Services. 
* The jBPM-EE services all leverage `@Required` [EJB Transaction annotations](http://docs.oracle.com/javaee/6/api/javax/ejb/TransactionAttributeType.html).
  * This ensures that the jBPM-EE services are executed within a transaction.
  * As long as your application starts and leverages JTA transactions, the jBPM-EE Services will coordinate their transactions with your existing JTA transaction.
* Leveraging embedded mode allows the developers to easily inject the jBPM-EE services as Local EJBs by leveraging the `@EJB` and `@Inject` annotations.
  * Because these are remote EJBs, JNDI lookups are required within the `@EJB` annotation.
```java
@EJB(lookup = "java:global/jbpm-ee-services/AsyncCommandExecutorBean!org.jbpm.ee.services.ejb.remote.AsyncCommandExecutorRemote")
private AsyncCommandExecutorRemote asyncCommandExecutorService;
	
@EJB(lookup = "java:global/jbpm-ee-services/ProcessServiceBean!org.jbpm.ee.services.ejb.remote.ProcessServiceRemote")
private ProcessServiceRemote processService;
	
@EJB(lookup = "java:global/jbpm-ee-services/TaskServiceBean!org.jbpm.ee.services.ejb.remote.TaskServiceRemote")
private TaskServiceRemote taskService;

@EJB(lookup = "java:global/jbpm-ee-services/WorkItemServiceBean!org.jbpm.ee.services.ejb.remote.WorkItemServiceRemote")
private WorkItemServiceRemote workItemService;

@EJB(lookup = "java:global/jbpm-ee-services/WorkItemServiceBean!org.jbpm.ee.services.ejb.remote.WorkItemServiceRemote")
private WorkItemServiceRemote workItemService;

@EJB(lookup = "java:global/jbpm-ee-services/RuleServiceBean!org.jbpm.ee.services.ejb.remote.RuleServiceRemote")
private RuleServiceRemote ruleServiceRemote;
```

### Remote-Standalone Mode
jBPM-EE also supports remote execution between **separate servers**.  Just like embedded and collocated, this model shares the same Java APIs!  There are several communication protocols that can be used when leveraging this approach: REST, SOAP, or Remote EJB.  This mode may be used when an application needs to scale it's tiers independently.  Need to scale up jBPM?  Deploy more JBoss EAP nodes with jBPM-EE services deployed.  Need to scale the Custom Application?  Add more JBoss EAP nodes to the Custom Application cluster. 

[[images/deployment-architecture/remote.png|height=350px|align=center]]

**When should you leverage remote-standalone mode, and what are your trade offs with the different protocols?**
* Because the jBPM-EE services are deployed on a separate cluster than the Custom Application deployment, it allows independent scaling of the tiers.
[[images/deployment-architecture/remote-visual.png|height=320px|align=center]]
* Because SOAP and REST are supported, jBPM-EE can be integrated with other technologies outside of just Java.
* SOAP and Rest [do not support distributed transactions](http://en.wikipedia.org/wiki/Distributed_transaction), while Remote EJBs do.  Therefore, if you need your application to participate in the same transaction as the workflow you are interacting with, it is recommended to use the Remote EJB interface.
* Calling the jBPM-EE services from Java, but still want to use REST or SOAP?  
  * No problem! jBPM-EE provides Java clients that communicate over these protocols.  
```java
//REST
ProcessService processService = RestClientFactory.getProcessService(REST_URL);
TaskService taskService = RestClientFactory.getTaskService(REST_URL);
WorkItemService workItemService = RestClientFactory.getWorkItemService(REST_URL);
RuleService ruleService = RestClientFactory.getRuleService(REST_URL);

//SOAP
ProcessService processService = SoapClientFactory.getProcessService(PROCESS_SERVICE_URL);
TaskService taskService = SoapClientFactory.getTaskService(TASK_SERVICE_URL);
WorkItemService workItemService = SoapClientFactory.getWorkItemService(WORK_ITEM_SERVICE_URL);
RuleService ruleService = SoapClientFactory.getRuleService(RULE_SERVICE_URL);
```

To generate this project you can use the [jbpm-ee-remote-archetype](https://github.com/redhat-consulting/jbpm-ee/wiki/Archetypes#collocated-and-remote-standalone).