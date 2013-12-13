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

A session is the runtime interface to interact with the engine.  Session can be in memory or persisted.  jBPM-EE leverages a per-process-instance session strategy.