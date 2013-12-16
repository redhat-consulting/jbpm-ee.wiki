jBPM-EE offers APIs for interacting with jBPM asynchronously.  jBPM-EE provides Local and Remote EJB interfaces for interacting with jBPM asynchronously.  This approach can be valuable when kicking off or modifying workflow state in bulk.

* Local EJB Interface: `org.jbpm.ee.services.ejb.local.AsyncCommandExecutorLocal`
* Remote EJB Interface: `org.jbpm.ee.services.ejb.remote.AsyncCommandExecutorRemote`

Pictured in the diagram below, the jBPM-EE Command Executor 
[[https://github.com/redhat-consulting/jbpm-ee/wiki/images/transactions/tx5.png|height=400px|align=center]]



