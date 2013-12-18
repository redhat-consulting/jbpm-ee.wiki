To find out more about how to register Work Item Handlers, please take a look at the [JBPM EE Kjar Sample]( https://github.com/redhat-consulting/jbpm-ee/tree/master/jbpm-ee-samples/jbpm-ee-kjar-sample)


##Registering Work Item Handlers##
The jBPM-EE project loads the Work Item Handler from a file [WorkDefinitions.wid] in the KJar's META-INF directory.  The file needs to register all Work Item Handlers leveraged by the workflow.
* [Sample WorkDefinitions.wid](https://github.com/redhat-consulting/jbpm-ee/tree/master/jbpm-ee-samples/jbpm-ee-kjar-sample/src/main/resources/META-INF/WorkDefinitions.wid)
```
[
  [
    "name" : "Custom Handler",
    "displayName" : "Custom Handler",
    "defaultHandler" : "org.jbpm.ee.test.TestHandler",
    "dependencies" : [
    ]
  ]
]
```

Make sure you specify the "defaultHandler" property, which should map to the class you want to implement for the Work Item Handler, as seen in the example.

<pre>
kjarApp
|____pom.xml
|____src
| |____main
| | |____java
| | | |____barpackage
| | | | |____LoanOrder.java
| | | | |____TestHandler.java
| | |____resources
| | | |____META-INF
| | | | |____drools.rulebase.conf
| | | | |____kmodule.info
| | | | |____kmodule.xml
<b>| | | | |____WorkDefinitions.wid</b>
| | | |____testTaskProcess.bpmn2
| | | |____testWorkItemProcess.bpmn2
</pre>