In this tutorial you will learn how to create a custom KJAR using the provided jbpm-ee-kjar-archetype and use it in a new remote application that wass created using the jbpm-ee-remote-archetype in [Tutorial 2](https://github.com/redhat-consulting/jbpm-ee/wiki/Tutorial-2:-Sample-Remote-Project-from-Archetype).

####Prerequisites:####
Tutorial 1
Tutorial 2
Tutorial 3

In order to be able to complete this tutorial, please [follow guide to install the jBPM Eclipse Plugin](http://docs.jboss.org/jbpm/v6.0/userguide/jBPMEclipseJBPM.html).


####Create KJAR Application Based on Archetype####

Create an application **kjar-app** created from jbpm-ee-kjar-archetype.

Let's study the layout of the **kjar-app** in order to modify and deploy our own. We'll have to modify the files that are in bold.

<pre>
kjar-app
├── pom.xml
└── src
    └── main
        ├── java
        │   └── my
        │       └── test
        │           ├── <b>LoanOrder.java</b>
        │           └── TestHandler.java
        └── resources
            ├── META-INF
            │   ├── <b>WorkDefinitions.wid</b>
            │   ├── <b>drools.rulebase.conf</b>
            │   ├── kmodule.info
            │   └── kmodule.xml
            ├── <b>testTaskProcess.bpmn2</b>
            └── <b>testWorkItemProcess.bpmn2</b>
</pre>

Once we are finished with modifications to the kjar-app


Modify the wid file and deisgnate your work item handler class
the class has to implement WorkItemHandler
drools.rulebase.conf should have only one entry in it which points to the location of the *.wid file… show the file

after you’re happy with the kjar, install it into your local maven repository (mvn install)


Elaborate on the project created with remote archetype
this is already familiar from tutorial 3.


What are the mods necessary to use the newly created remote artifact?

BaseTest:34-39

protected static final KieReleaseId taskTestReleaseId = new KieReleaseId("org.jbpm.jbpm-ee", "jbpm-ee-kjar-sample", "1.0.0-SNAPSHOT");

protected static final String taskTestProcessId = "testTaskProcess.bpmn2";


protected static final KieReleaseId loanTestReleaseId = new KieReleaseId("org.jbpm.jbpm-ee", "jbpm-ee-kjar-sample", "1.0.0-SNAPSHOT");

protected static final String loanTestProcessId = "testWorkItemProcess.bpmn2";