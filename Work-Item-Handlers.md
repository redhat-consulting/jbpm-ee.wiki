Please take a look at the sample under:
* https://github.com/redhat-consulting/jbpm-ee/tree/master/jbpm-ee-samples/jbpm-ee-kjar-sample

The jBPM-EE project loads the Work Item Handler from a file [WorkDefinitions.wid] in the KJar's META-INF directory.  The file needs to register all Work Item Handlers leveraged by the workflow.
* https://github.com/redhat-consulting/jbpm-ee/tree/master/jbpm-ee-samples/jbpm-ee-kjar-sample/src/main/re,sources/META-INF/WorkDefinitions.wid

Make sure you specify the "defaultHandler" property, which should map to the class you want to implement for the Work Item Handler, as seen in the example.
