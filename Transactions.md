Discussion of transaction scope between REST, Soap, JMS, and EJB.

## Distributed Transactions with Local and Remote EJBs
The following diagram describes that when using the EJB interfaces (Local and Remote), the JTA transaction started by your application will be assumed and continued by jBPM.  jBPM will participate in that transaction.  If jBPM encounters an exception, the calling transaction will be rolled back.  If the application encounters an exception after calling jBPM, the jBPM transaction will subsequently be rolled back.
 
[[images/transactions/tx2.png|height=400px|align=center]]

## Transactions with SOAP and RESTful Interface

[[images/transactions/tx1.png|height=400px|align=center]]

[[images/transactions/process1.png|align=center]]
[[images/transactions/process2.png|align=center]]
[[images/transactions/process3.png|align=center]]
[[images/transactions/tx3.png|height=80px|align=center]]
[[images/transactions/tx4.png|height=100px|align=center]]