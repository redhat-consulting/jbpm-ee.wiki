[Watch the Video](http://www.youtube.com/watch?v=kbDKdNUsoBw)

Once the applications from Tutorial 1 and 2 were configured and deployed properly, JBoss EAP will register EJB, ReST, and SOAP endpoints and announce them in the server log. Please use the urls to test your services.

##Prerequisites##
* [Tutorial 1](https://github.com/redhat-consulting/jbpm-ee/wiki/Tutorial-1:-mySQL-configuration-and-JBoss-EAP-Data-Source-Setup)
* [Tutorial 2](https://github.com/redhat-consulting/jbpm-ee/wiki/Tutorial-2:-Sample-Remote-Project-from-Archetype)
* [SoapUI](http://www.soapui.org/)

##Test Endpoints##

The deployment logs contain the registered endpoints for custom-application-remote.war,

<pre>
17:54:40,161 INFO  [org.jboss.ws.cxf.metadata] (MSC service thread 1-2) JBWS024061: Adding service endpoint metadata: id=org.jbpm.ee.test.RestTest
 address=<b>http://localhost:8080/custom-application-remote/RestTest</b>
 implementor=org.jbpm.ee.test.RestTest
 serviceName={http://jbpm.org/v6/RestTest/wsdl}RestTest
 portName={http://jbpm.org/v6/RestTest/wsdl}RestTestPort
 annotationWsdlLocation=null
 wsdlLocationOverride=null
 mtomEnabled=false
17:54:40,161 INFO  [org.jboss.ws.cxf.metadata] (MSC service thread 1-2) JBWS024061: Adding service endpoint metadata: id=org.jbpm.ee.test.SoapTest
 address=<b>http://localhost:8080/custom-application-remote/SoapTest</b>
 implementor=org.jbpm.ee.test.SoapTest
 serviceName={http://jbpm.org/v6/SoapTest/wsdl}SoapTest
 portName={http://jbpm.org/v6/SoapTest/wsdl}SoapTestPort
 annotationWsdlLocation=null
 wsdlLocationOverride=null
 mtomEnabled=false
17:54:40,162 INFO  [org.jboss.ws.cxf.metadata] (MSC service thread 1-2) JBWS024061: Adding service endpoint metadata: id=EJBRemoteTest
 address=<b>http://localhost:8080/custom-application-remote/EJBRemoteTest/EJBRemoteTest</b>
 implementor=org.jbpm.ee.test.EJBRemoteTest
 serviceName={http://jbpm.org/v6/EJBRemoteTest/wsdl}EJBRemoteTest
 portName={http://jbpm.org/v6/EJBRemoteTest/wsdl}EJBRemoteTestPort
 annotationWsdlLocation=null
 wsdlLocationOverride=null
 mtomEnabled=false
</pre>

Please use the addresses from your server's logs to test the endpoints via SoapUI. For more information on how to test the endpoints using SoapUI, please [refer to the video](http://www.youtube.com/watch?v=kbDKdNUsoBw).