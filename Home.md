# The RDF-2-PG Converter

rdf2pg is a framework to convert from RDF data to labelled property graphs (or, [PG][10]), aiming at 
supporting custom mapping from RDF data models to any target PG format or graph database.

At the moment, we have used the core libraries to write an [RDF-to-graphml format][20], and to 
[rewrite the original RDF-to-Neo4j][30] converter that the project has originated from.

[10]: https://neo4j.com/blog/rdf-triple-store-vs-labeled-property-graph-difference
[20]: https://github.com/Rothamsted/rdf2pg/tree/master/rdf2graphml
[30]: https://github.com/Rothamsted/rdf2pg/tree/master/rdf2neo


# Introduction

While RDF, the Semantic Web stack and the linked data approach are solid foundations for data 
modelling and standardisation, ever more graph-oriented datasets are being managed by means of 
graph databases such as Neo4j, or technological stacks like TinkerPop/Gremlin. Such technologies 
are based on the so called [labelled property graph model][10] (PG), which is similar to the 
triple-based RDF model, but with significant differences, such as support to relations with 
attributes.

The two approaches aren't necessarily opposed, on the contrary, in the Knetminer project,
[we take advantages of the complementary set of pros/cons][40] that come from both. For that reason, we 
have initially developed the [rdf2neo tool][50], to convert our own RDF-based data models onto 
similar Neo4j databases. Later, we have generalised the core components of the tool to support conversions 
to other graph databases and PG formats, and we have used implemented an [rdf2graphml tool][60], to support 
the needs of [TODO: Carlos affiliation].

[40]: https://github.com/Rothamsted/rdf2pg/wiki/Publications
[50]: https://github.com/Rothamsted/rdf2pg/tree/master/rdf2neo-cli
[60]: https://github.com/Rothamsted/rdf2pg/tree/master/rdf2graphml-cli


# Where to go from here

* [Downloads](Downloads)
* [Mapping RDF to PG using SPARQL](Mapping-RDF-to-PG-using-SPARQL)
* [Spring-based Configuration](Spring-based-Configuration)
* [Details about the RDF Mapping](Details-about-RDF-Mapping)
* [Publications](Publications)
* [The rdf2neo Converter](The-rdf2neo-Converter)
* [The rdf2graphml Converter](The-rdf2graphml-Converter)
* [rdf2pg Architecture](rdf2pg-Architecture)
* [Miscellanea](Miscellanea)