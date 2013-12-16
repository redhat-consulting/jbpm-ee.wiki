jBPM-EE offers APIs for interacting with jBPM asynchronously.  jBPM-EE provides Local and Remote EJB interfaces for interacting with jBPM asynchronously.  This approach can be valuable when kicking off or modifying workflow state in bulk.  Both Local and Remote provide the same methods.  

* Local EJB Interface: `org.jbpm.ee.services.ejb.local.AsyncCommandExecutorLocal`
* Remote EJB Interface: `org.jbpm.ee.services.ejb.remote.AsyncCommandExecutorRemote`

Pictured in the diagram below, the calling application interacts with the AsyncCommandExecutor bean, which transparently queues commands via JMS.  Note that because of the semantics of JMS, the jBPM-EE execution of the Command objects will be executed in a separate transaction from the calling application.
[[https://github.com/redhat-consulting/jbpm-ee/wiki/images/transactions/tx5.png|height=400px|align=center]]

The `AsyncCommandExecutor` service provides a `execute` method, which returns a unique request identifier.  The `pollResponse` method may be used to asynchronously poll for a response to the request, provided the unique request identifier.  The `AsyncCommandExecutor` accepts all standard jBPM Command objects.

jBPM Process Commands include:
```
org.drools.core.command.runtime.process.AbortProcessInstanceCommand
org.drools.core.command.runtime.process.AbortWorkItemCommand
org.drools.core.command.runtime.process.CompleteWorkItemCommand
org.drools.core.command.runtime.process.CreateCorrelatedProcessInstanceCommand
org.drools.core.command.runtime.process.CreateProcessInstanceCommand
org.drools.core.command.runtime.process.GetProcessEventListenersCommand
org.drools.core.command.runtime.process.GetProcessIdsCommand
org.drools.core.command.runtime.process.GetProcessInstanceByCorrelationKeyCommand
org.drools.core.command.runtime.process.GetProcessInstanceCommand
org.drools.core.command.runtime.process.GetProcessInstancesCommand
org.drools.core.command.runtime.process.GetWorkItemCommand
org.drools.core.command.runtime.process.RegisterWorkItemHandlerCommand
org.drools.core.command.runtime.process.SetProcessInstanceVariablesCommand
org.drools.core.command.runtime.process.SignalEventCommand
org.drools.core.command.runtime.process.StartCorrelatedProcessCommand
org.drools.core.command.runtime.process.StartProcessCommand
org.drools.core.command.runtime.process.StartProcessInstanceCommand
```


