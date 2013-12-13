Discussion of the required maven dependencies per client type. 

####Remote####

```
commons-lang:commons-lang:jar:2.6:compile
org.jbpm.jbpm-ee:jbpm-ee-client-remote:jar:1.0.0-SNAPSHOT:compile
org.jbpm.jbpm-ee:jbpm-ee-client-ws:jar:1.0.0-SNAPSHOT:compile
org.jbpm.jbpm-ee:jbpm-ee-kjar-sample:jar:1.0.0-SNAPSHOT:compile
org.drools:drools-core:jar:6.0.0.Final:compile
```


####Embedded####

```
org.kie:kie-api:jar:6.0.0.Final:provided
org.kie.remote:kie-services-client:jar:6.0.0.Final:provided
commons-lang:commons-lang:jar:2.6:compile
org.jbpm.jbpm-ee:jbpm-ee-client-local:jar:1.0.0-SNAPSHOT:provided
org.jbpm.jbpm-ee:jbpm-ee-kjar-sample:jar:1.0.0-SNAPSHOT:compile
```