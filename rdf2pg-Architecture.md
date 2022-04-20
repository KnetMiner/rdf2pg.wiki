The figure below shows how rdf2pg is organised.  

As [discussed elsewhere](Mapping-RDF-to-PG-using-SPARQL.md), the framework is based on the idea of 
extracting PG elements from RDF by means of SPARQL queries. This is done by node processors and 
relation processors, which run the identifier queries (eg, node's IRIs extractions). A processor 
collects tuples from the query, groups them in batches and passes each batch to a parallel handler. 
The handler usually runs the detail-extraction query (eg, it gets all the properties of a node) and 
finally uses all the obtained RDF data to 'make' the corresponding PG entity, eg, it issues a 
CREATE Cypher command against a Neo4j server, or it writes a graphml fragment to describe the 
node. We use the 'make' verb here in the attemp to capture general processes, which range from
writing to a file to sending data language commands to a database, or even writing a different 
flavour of RDF.  

The SPARQL queries rely on a Jena/TDB database, which must be populated from the input RDF files as 
a first step of the conversion, which is common to any specific rdf2pg target. We use TDB because 
it gives perfomance and practically advantages with respect to a remote SPARQL endpoint. For 
instance, we don't need to paginate the queries (ie, `LIMIT/OFFSET`), which is often a performance 
bottleneck in SPARQL. We plan to support generic endpoints for this conversion step in future, and possibly to experiment with the [HDT format](https://www.rdfhdt.org/).


<img src = "rdf2pg-arch.png" alt = "rdf2pg architecture" />

# Developing a New Property Graph target

*TODO: this is hard to follow, we plan to write an hands-on tutorial, showing how to realise a new target
converter.*

If you want to develop a new rdf2pg target, ie, convert to a new property graph format or graph 
database, the following are the the main elements to consider.

* The rdf2pg basic elements are arranged as a [core library][10] and a 
  [command line interface core library][20]. Quite expectedly, the first contains the elements 
	described in the previous section, while the CLI core contains facilities to wrap your new target
	library with a command line interface.
* We recommend that you arrange your new target code in a similar way, that is, a library working 
	the conversion that can be invoked programmatically, and a CLI tool that uses the former. The two 
	can be arranged as Maven modules, as for the case of rdf2neo and rdf2graphml.
* Likely, most of the conversion is going to be done by your extension of [`PGNodeHandler`][30] and
  [`PGRelationHandler`][40], that is, the components that get node/relation identifiers, fetche 
	further details and finally make the corresponding PG entities.  See what already exists for 
	rdf2neo/rdf2graphml
* You also need to extend [`PGNodeMakeProcessor`][50] and [`PGRelationMakeProcessor`][60], that is
  the components that fetch the entity identifiers and invoke the handlers above in batches (ie, 
	the first part of the conversion pipeline described above). These are marked as abstract classes, 
	in order to force an extension that at least binds them to the corresponding handler you want to 
	use in your target-specific package, which is done by means of the [Java generics][70] that those 
	classes use. That said, in most cases probably you don't need any acutal code in these 
	extensions, since the SPARQL fetching part is likely to be independent on any specific PG target.
	Similarly, your handlers can reuse the [`RdfDataManager`][80] methods to fetch node/relation details.
* Likely, you will be able to reuse [`ConfigItem`][90], that is, the component to get 
  [configuration information from Spring](Spring-based-Configuration.md) files, such as SPARQL 
	queries. These info are usually the same for all the possible PG targets, however, 
	[`Neo4jConfigItem`][100] is an example where this class is extended with additional configuration
	options.
* The whole mapping+conversion process is started by some extension of [`MultiConfigPGMaker`][110], 
	which uses some kind of `ConfigItem` to instantiate single-type conversion components, coded 
	by the class [`SimplePGMaker`][120] and its extensions. Similarly to the previous point, these
	skeleton classes formally require local extensions, but usually shouldn't need much specific 
	logics, since they manage a general process that is common to any kind of mapping/conversion.
* In the command line package, what usually instantiates and uses a `MultiConfigPGMaker` extension
  is a subclass of the [`Rdf2PgCommand`][130] class, where the latter is a CLI skeleton, invoking all 
	of the mapping+conversion process described above starting from CLI arguments. This includes
	the processing of common arguments (eg, inpu TDB path) and by extending this class for your 
	specific CLI, you'll have these options available and parsed automatically.
* Note that the CLI architecture is based on Spring: a converter (script) is expected to invoke 
  [`Rdf2PGCli`][140], the `main()` method in this class loads a Spring context (via `getInstance()`), 
	so that Spring will auto-wire the `command` field in the same class, by looking for a subclass of 
	`Rdf2PgCommand`, that is, the concrete implementation of the converter CLI invoker. This implies that 
	in your own target-specific converter there should be only one implementation of such class, to be used 
	as an entry point for Spring. See also the `@ComponentScan` annotion in `Rdf2PGCli`.
* Note that there is an even more general super-class of `Rdf2PgCommand`, which is [`CliCommand`][135]. 
  This is a simple general placeholder, which could be used for rdf2pg-related commands that don't
	share the common elements in `Rdf2PgCommand`, eg, if they do some maintenance and don't require
	configuration or RDF input.

[10]: https://github.com/Rothamsted/rdf2pg/tree/master/rdf2pg-core
[20]: https://github.com/Rothamsted/rdf2pg/tree/master/rdf2pg-core-cli
[30]: https://github.com/Rothamsted/rdf2pg/blob/master/rdf2pg-core/src/main/java/uk/ac/rothamsted/kg/rdf2pg/pgmaker/support/PGNodeHandler.java
[40]: https://github.com/Rothamsted/rdf2pg/blob/master/rdf2pg-core/src/main/java/uk/ac/rothamsted/kg/rdf2pg/pgmaker/support/PGRelationHandler.java
[50]: https://github.com/Rothamsted/rdf2pg/blob/master/rdf2pg-core/src/main/java/uk/ac/rothamsted/kg/rdf2pg/pgmaker/support/PGNodeMakeProcessor.java
[60]: https://github.com/Rothamsted/rdf2pg/blob/master/rdf2pg-core/src/main/java/uk/ac/rothamsted/kg/rdf2pg/pgmaker/support/PGRelationMakeProcessor.java
[70]: https://docs.oracle.com/javase/tutorial/java/generics/types.html
[80]: https://github.com/Rothamsted/rdf2pg/blob/master/rdf2pg-core/src/main/java/uk/ac/rothamsted/kg/rdf2pg/pgmaker/support/rdf/RdfDataManager.java
[90]: https://github.com/Rothamsted/rdf2pg/blob/master/rdf2pg-core/src/main/java/uk/ac/rothamsted/kg/rdf2pg/pgmaker/ConfigItem.java
[100]: https://github.com/Rothamsted/rdf2pg/blob/master/rdf2neo/src/main/java/uk/ac/rothamsted/kg/rdf2pg/neo4j/load/Neo4jConfigItem.java
[110]: https://github.com/Rothamsted/rdf2pg/blob/master/rdf2pg-core/src/main/java/uk/ac/rothamsted/kg/rdf2pg/pgmaker/MultiConfigPGMaker.java
[120]: https://github.com/Rothamsted/rdf2pg/blob/master/rdf2pg-core/src/main/java/uk/ac/rothamsted/kg/rdf2pg/pgmaker/SimplePGMaker.java
[130]: https://github.com/Rothamsted/rdf2pg/blob/master/rdf2pg-core-cli/src/main/java/uk/ac/rothamsted/kg/rdf2pg/cli/Rdf2PgCommand.java
[135]: https://github.com/Rothamsted/rdf2pg/blob/master/rdf2pg-core-cli/src/main/java/uk/ac/rothamsted/kg/rdf2pg/cli/CliCommand.java
[140]: https://github.com/Rothamsted/rdf2pg/blob/master/rdf2pg-core-cli/src/main/java/uk/ac/rothamsted/kg/rdf2pg/cli/Rdf2PGCli.java
