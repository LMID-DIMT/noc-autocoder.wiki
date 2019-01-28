### Prerequisites:
* NOC Autocoder Eclipse project package
* Eclipse IDE
* Java 8

### Deploying Mahout models to production _(Linux/Java environment)_

  1. Clone or download this repo

  2. Copy the folder _noc-autocoder-mahout_ to your active Eclipse worskpace

  3. Open Eclipse IDE and import the folder as _Existing Projects into workspace_
 
  4. Navigate to the source package folder and run _TestNaiveBayesClassifier.java_ in Eclipse

  5. You can tweak the code and test the model by adding more test documents such as your own CV, free text input, etc.

### Serving ML model through RESTful API for consumption

The provided Java class can be easily integrated into any web application container such as Apache Tomcat. To expose the data output from the classifier model to a variety of representation media types such as JSON, XML or text, RESTful Web services frameworks such as Jersey works perfectly. Jersey RESTful Web Services framework is open source, production quality, framework for developing RESTful Web Services in Java that provides support for JAX-RS APIs and serves as a JAX-RS (JSR 311 & JSR 339) Reference Implementation.


### Scaling Web Services for production

A clustered architecture using a combination of load balancing, multiple server to process the balanced load, and session replication facilitates horizontal scaling implementations to handle the distribution of network traffic across a group of servers. A practical implementation of a load balancer in an enterprise-grade architecture for production is illustrated below:

[Implementation of a load balancer in a cluster architecture](https://github.com/LMID-DIMT/noc-autocoder/blob/master/docs/LMI-Cluster-Architecture.pdf)





***
#### Reference

[https://jersey.github.io](https://jersey.github.io/)

[http://tomcat.apache.org](http://tomcat.apache.org/)


