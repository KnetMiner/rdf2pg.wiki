# Default labels

Every PG node created by rdf2pg tools must have at least a default label, to which further labels can be added. There a default value for such label, 'Resource', which can be changed via the configuration property `defaultNodeLabel`: 

```xml
<beans...>
  ...
  <bean id = "defaultNodeLabel" class = "java.lang.String">
    <constructor-arg value = "ItemNode" />
  </bean>
  ...
</beans>
```

# ID Converters

Labels, relation types and node/relation property names can be converted from URIs or literals. We have a simple [default converter][10] that does that. You can define your own converter and configure it via Spring, by using the beans named `nodeLabelIdConverter`, `relationIdConverter`, `propertyIdConverter`. For instance:

```xml
<beans...>
   <!-- 
     Must be a class implementing java.util.function.Function<String, String>, which takes a IRI and returns an identifier.
     If your class needs config values, either in the constructor or via bean setters, you can use the usual Spring syntax to pass them.  
   --> 
  <bean id = "nodeLabelIdConverter" class = "my.package.MyCustomIdConverter" />
</beans>
```

An example of how a new converter might be:

```java
public class DefaultIri2IdConverter implements Function<String, String>
{
  @Override
  public String apply ( String iri )
  {
    String prefix = IRIUtils.prefix ( iri );
    String id = IRIUtils.lastFragment ( iri ); // possibly the whole IRI
    return prefix == null ? id : prefix + ":" + id; // i.e., a CURIE
  }
}
```

[10]: https://github.com/Rothamsted/rdf2pg/blob/master/rdf2pg-core/src/main/java/uk/ac/rothamsted/kg/rdf2pg/idconvert/DefaultIri2IdConverter.java

## General configuration and Handling of big value properties

rdf2pg has a small set of general-purpose configuration options that control how it deals with
property values that are unusually long strings, or multi-valued properties with an unusually
large number of values. These options are applied to any configured type to be converted, so they're defined
separately from `ConfigItem` blocks.

For the full list of options and their semantics (truncation, error, ignore modes, etc.), see the
source and its Javadoc:

- [`GeneralConfig`](https://github.com/Rothamsted/rdf2pg/blob/master/rdf2pg-core/src/main/java/uk/ac/rothamsted/kg/rdf2pg/pgmaker/GeneralConfig.java) — the base configuration, used by all converters.
- [`Neo4jGeneralConfig`](https://github.com/Rothamsted/rdf2pg/blob/master/rdf2neo/src/main/java/uk/ac/rothamsted/kg/rdf2pg/neo4j/load/Neo4jGeneralConfig.java) — the Neo4j-specific defaults (see below).

As with any other bean, you can override these defaults from your app's Spring XML config. See
[`BigValuesIT`](https://github.com/Rothamsted/rdf2pg/blob/master/rdf2neo-cli/src/test/java/uk/ac/rothamsted/kg/rdf2pg/neo4j/cli/BigValuesIT.java) for worked examples, both of overriding the config from XML and of the resulting truncate/error behaviour on actual data.

### Why this matters for Neo4j

Truncating long strings and capping the size of multi-valued (set) properties is particularly
important when targeting Neo4j, because Neo4j's indexes have known limitations with very long
string values and very large lists — see [Index limitations and workarounds][20] for details. Because of this, `Neo4jGeneralConfig` (the config rdf2neo wires in by default) uses stricter defaults than the generic `GeneralConfig`, truncating/ignoring big values rather than leaving them unbounded.

[20]: https://neo4j.com/developer/kb/index-limitations-and-workaround/
