FedX can be configured as a Repository in the RDF4J Workbench, e.g. to use the inherent infrastructure for publishing the federation as a single SPARQL endpoint.

## Steps

* Follow the documentation on [http://docs.rdf4j.org/server-workbench-console/](http://docs.rdf4j.org/server-workbench-console/) to setup and deploy the RDF4J workbench
* Start the RDF4J workbench once and make sure it is running. Then shutdown the webserver
* Deploy the FedX binary (i.e. fedx-6.0.0.jar) in the _rdf4j-server_ webapp (e.g. in a standard Tomcat installation to _<TOMCAT-HOME>/webapps/rdf4j-server/WEB-INF/lib/fedx-6.0.0.jar_)
* Optionally configure the _rdf4j-server_ web application to inject the RDF4J repository resolver into FedX (see next section for details)
* Create a FedX repository
  * Locate the RDF4J application directory (Hint: see [http://docs.rdf4j.org/server-workbench-console/#_application_directory_configuration](http://docs.rdf4j.org/server-workbench-console/#_application_directory_configuration))
  * Create a FedX repository configuration by copying the required files (see "Sample Configuration") to the _repositories_ directory (that exists in the application directory)
* Restart the RDF4J workbench and check the state of the FedX federation

**Notes**

*Logging output can be found in _logs/main.log _(in the RDF4J application directory) as well as in the tomcat logs (e.g. catalina.out and catalina.log)


## Injecting the RDF4J repository manager into FedX

In order to access a repository managed within the RDF4J Server itself (e.g. a local native store), FedX needs to be made aware of how to resolve the repository. This can be achieved by injecting the RDF4J repository manager into FedX as described in the following.

* Locate the _rdf4j-server_ webapp configuration (e.g. `<TOMCAT-HOME>/webapps/rdf4j-server/WEB-INF/rdf4j-http-server-servlet.xml`)
* Add the following snippet below the definition of the _rdf4jRepositoryManager_ bean to configure the FedX repository resolver

<pre>
&lt;!-- Inject the local repository manager as RepositoryResolver into FedX --&gt;
&lt;bean id="fedxRepositoryResolver"
	class="com.fluidops.fedx.repository.FedXRepositoryResolverBean"
	scope="singleton" init-method="init" destroy-method="destroy"&gt;
	&lt;property name="repositoryResolver" ref="rdf4jRepositoryManager" /&gt;
&lt;/bean&gt;
</pre>

<p>With this configuration it is possible to reference any existing repository managed by the RDF4J Server as
<i>ResolvableEndpoint</i> in the data configuration. See below for an example.


<h3>Sample Repository configuration</h3>

```
<!-- Inject the local repository manager as RepositoryResolver into FedX -->
<bean id="fedxRepositoryResolver"
	class="com.fluidops.fedx.repository.FedXRepositoryResolverBean"
	scope="singleton" init-method="init" destroy-method="destroy">
	<property name="repositoryResolver" ref="rdf4jRepositoryManager" />
</bean>
```

Repositories in the RDF4J workbench are configured using _config.ttl_ file in the _repositories_ folder of the application directory.

Each repository is represented by a folder (i.e. the data directory) and a _config.ttl _file. For FedX we require two additional files, the _fedx configuration file_ and the _data configuration file_ (representing 
the federation members).

In order to configure FedX create the configuration the samples below. If the configuration was successful, you
can access the SPARQL endpoint at _http://localhost:8080/rdf4j-workbench/repositories/%myFederation%/summary_.
The SPARQL endpoint is accessible at _http://localhost:8080/rdf4j-server/repositories/%myFederation%_.

**Directory structure**

```
/repositories
  + myFederation
    - config.ttl
    - fedxConfig.prop
    - dataConfig.ttl
```

Note that _myFederation_ is the repository identifier in the RDF4J workbench. This must the same as the _repositoryId_ in config.ttl.

**config.ttl**

```
#
# RDF4J configuration template for a FedX Repository
#
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix rep: <http://www.openrdf.org/config/repository#> .
@prefix fedx: <http://www.fluidops.com/config/fedx#> .

[] a rep:Repository ;
   rep:repositoryImpl [
      rep:repositoryType "fedx:FedXRepository" ;
      fedx:fedxConfig "fedxConfig.prop" ;
      fedx:dataConfig "dataConfig.ttl" ;
   ];
   rep:repositoryID "myFederation" ;
   rdfs:label "FedX Federation" .
```

Note that locations are relative to the FedX data directory.


**fedxConfig.prop**

Specifies the configuration of FedX, see the documentation on configuration for details.

```
# FedX Configuration
#
# Have a look at the documentation to get information on
# possible configuration settings

#debugQueryPlan = true
```


**dataConfig.ttl**

This file specifies the federation members, see the documentation on data configurations for details.

```
@prefix sd: <http://www.w3.org/ns/sparql-service-description#> .
@prefix fedx: <http://www.fluidops.com/config/fedx#> .

<http://myNtiveStore> a sd:Service ;
	fedx:store "ResolvableRepository" ;
	fedx:repositoryName "myNativeStore" .
	
<http://DBpedia> a sd:Service ;
	fedx:store "SPARQLEndpoint";
	fedx:SPARQLEndpoint "http://dbpedia.org/sparql";
	fedx:supportsASKQueries "false" .
```