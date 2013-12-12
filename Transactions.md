Discussion of transaction scope between REST, Soap, JMS, and EJB.

## Distributed Transactions with Local and Remote EJBs
The following diagram describes that when using the EJB interfaces (Local and Remote), the JTA transaction started by your application will be assumed and continued by jBPM.  jBPM will participate in that transaction.  If jBPM encounters an exception, the calling transaction will be rolled back.  If the application encounters an exception after calling jBPM, the jBPM transaction will subsequently be rolled back.
 
[[https://github.com/redhat-consulting/jbpm-ee/wiki/images/transactions/tx2.png|height=400px|align=center]]

## Transactions with SOAP and RESTful Interface
The following diagram describes that when using REST and SOAP interfaces, the transaction started by your application will be a separate transaction from the jBPM transaction.  This means, if the jBPM layer throws an exception, you will manually need to handle this in your code in terms of coordination with your application transaction.  Once the call to jBPM-EE SOAP/REST interfaces is successful, the jBPM-EE transaction is committed.  
[[https://github.com/redhat-consulting/jbpm-ee/wiki/images/transactions/tx1.png|height=400px|align=center]]

## Failure Scenarios
[[https://github.com/redhat-consulting/jbpm-ee/wiki/images/transactions/process1.png|align=center]]
[[https://github.com/redhat-consulting/jbpm-ee/wiki/images/transactions/process2.png|align=center]]
[[https://github.com/redhat-consulting/jbpm-ee/wiki/images/transactions/process3.png|align=center]]
[[https://github.com/redhat-consulting/jbpm-ee/wiki/images/transactions/tx3.png|height=80px|align=center]]
[[https://github.com/redhat-consulting/jbpm-ee/wiki/images/transactions/tx4.png|height=100px|align=center]]

###Knowledge Sessions###

A session is the runtime interface to interact with the engine.  Session can be in memory or persisted.  A session loads process instances on the fly.  By default, there are no process instances in a session, they are all loaded on demand.  A workflow does not have to be completed or resumed from the session that it was started.  There are 2 commonly used strategies: **session per request**, and **session per process instance**.

####Session per Request####
If your session does not contain any state and you do not use any timers, you can just instantiate a session on request and dispose it afterwards.  Session management is fairly simple, just create and dispose every time.

####Session per Process Instance####
If your session contains state or you are using timers, you can just instantiate a session when you start a workflow and dispose it after the workflow is completed.  You can have the same session active on multiple nodes if you want.  This means however that there is a risk of conflicting commits.  When you use a specific session per process instance, the chance of having multiple requests coming in for the same process instance is generally low.  When multiple session of the same instance try to commit at the same time, the first one will commit and all others will throw exception.  When timer is involved, Red Hat recommendation is to delegate those timers to an external component such as quartz scheduler.

In memory sessions can be disposed by call ksession.dispose().  Persisted sessions must be disposed of outside transaction, meaning that a transaction must be committed/rolled back before a session may be disposed.  Red Hat onsite engineer has developed a re-useable CMTDisposeCommand class for disposing of a ksession after a transaction is completed.

```java
        //ksession.dispose();
        CMTDisposeCommand disposeCommand = new CMTDisposeCommand();
        disposeCommand.setTransactionManager(transactionManager);
        disposeCommand.setStatefulKnowledgeSession(ksession);
        ksession.execute(disposeCommand);
```

CMTDisposeCommand complies with JTA.

The creation of Knowledge Sessions is designed to be inexpensive with regard to performance. 
Red Hat recommends getting a StatefulKnowledgeSession via a BRMS Facade, see AbstractBRMSManager.java inside brms-facade.zip.  This approach ensures no change to existing code when BAM report logger is added.

