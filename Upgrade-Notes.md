On this page we list some hints for upgrading major versions

## 5.x to 6.x

The 6.x release is not backwards compatible to the previous release. The following (minor) adjustments need to be considered when upgrading

**Data configuration**

In the [[data configuration|FedX-Data-Configuration]] the central namespace for properties has been modified. In addition, partially different properties are used. Existing configurations need to be adjusted to the new vocabulary. 

Before:

```
@prefix fluid: &lt;http://fluidops.org/config#>.

&lt;http://DBpedia> fluid:store "SPARQLEndpoint";
fluid:SPARQLEndpoint "http://dbpedia.org/sparql";
fluid:supportsASKQueries "false" .
```

Now:

```
@prefix sd: <http://www.w3.org/ns/sparql-service-description#> .
@prefix fedx: <http://www.fluidops.com/config/fedx#> .

<http://DBpedia> a sd:Service ;
	fedx:store "SPARQLEndpoint";
	sd:endpoint "http://dbpedia.org/sparql";
	fedx:supportsASKQueries false .
```

See also [[here|FedX-Data-Configuration] for more examples.


**Code refactorings**

In the 6.x release various code refactorings have been done, including

* The _Endpoint_ construct has now become an interface and is moved to the _com.fluidops.fedx.endpoint_ package
* The return type of the FedX Factory class is now a _com.fluidops.fedx.repository.FedXRepository_