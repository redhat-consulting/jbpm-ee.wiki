jBPM-EE offers APIs for interacting with jBPM asynchronously.  jBPM-EE provides Local and Remote EJB interfaces for interacting with jBPM asynchronously.  This approach can be valuable when kicking off or modifying workflow state in bulk.  Both Local and Remote provide the same methods.  

* Local EJB Interface: `org.jbpm.ee.services.ejb.local.AsyncCommandExecutorLocal`
* Remote EJB Interface: `org.jbpm.ee.services.ejb.remote.AsyncCommandExecutorRemote`

Pictured in the diagram below, the calling application interacts with the AsyncCommandExecutor bean, which transparently queues commands via JMS.  Note that because of the semantics of JMS, the jBPM-EE execution of the Command objects will be executed in a separate transaction from the calling application.
[[https://github.com/redhat-consulting/jbpm-ee/wiki/images/transactions/tx5.png|height=400px|align=center]]

The `AsyncCommandExecutor` service provides a `execute` method, which returns a unique request identifier.  The `pollResponse` method may be used to asynchronously poll for a response to the request, provided the unique request identifier.  The `AsyncCommandExecutor` accepts all standard jBPM Command objects.



