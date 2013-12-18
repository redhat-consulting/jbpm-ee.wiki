Clustering jBPM-EE requires that each node of the cluster points at the same jBPM databases.  Additionally, JMS should be setup to support clustering in your target container.

* JBoss EAP 6.1 provides a preconfigured High Availability (Clustered) configuration: standalone-full-ha.xml 
  * This configuration is setup for High Availability as well as Redistribution
  * Follow the documentation by Red Hat:
    * [Clustering JBoss EAP 6.x](https://access.redhat.com/site/documentation/en-US/JBoss_Enterprise_Application_Platform/6.1/html/Migration_Guide/sect-Clustering_Changes.html)



[[https://github.com/redhat-consulting/jbpm-ee/wiki/images/cluster/cluster1.png|height=210px|align=center]]
* Clustering
  * JMS Configuration
  * Database Diagram
* Database Information Update
  * Schema Locations
  * System Properties