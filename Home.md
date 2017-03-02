# Jackson jr

## License

Project is licensed under [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0.html)

## Documentation

### Javadocs

* 2.9 (pr1)
    * [jr-all](http://FasterXML.github.com/jackson-jr/javadoc/jr-all/2.9.pr1/)
    * [jr-objects](http://FasterXML.github.com/jackson-jr/javadoc/jr-objects/2.9.pr1/)
    * [jr-retrofit2](http://FasterXML.github.com/jackson-jr/javadoc/jr-retrofit2/2.9.pr1/)
    * [jr-stree](http://FasterXML.github.com/jackson-jr/javadoc/jr-stree/2.9.pr1/)
* 2.8
    * [jr-all](http://FasterXML.github.com/jackson-jr/javadoc/jr-all/2.8/)
    * [jr-objects](http://FasterXML.github.com/jackson-jr/javadoc/jr-objects/2.8/)
    * [jr-retrofit2](http://FasterXML.github.com/jackson-jr/javadoc/jr-retrofit2/2.8/)
    * [jr-stree](http://FasterXML.github.com/jackson-jr/javadoc/jr-stree/2.8/)
* 2.7
    * [jr-objects](http://FasterXML.github.com/jackson-jr/javadoc/jr-objects-2.7/)
    * [jr-retrofit2](http://FasterXML.github.com/jackson-jr/javadoc/jr-retrofit2-2.7/)
    * [jr-stree](http://FasterXML.github.com/jackson-jr/javadoc/jr-stree-2.7/)
* [[2.6 | http://FasterXML.github.com/jackson-jr/javadoc/2.6/]]
* [[2.5 | http://FasterXML.github.com/jackson-jr/javadoc/2.5/]]
* [[2.4 | http://FasterXML.github.com/jackson-jr/javadoc/2.4/]]
* [[2.3 | http://FasterXML.github.com/jackson-jr/javadoc/2.3.1/]]

### Other

* [Configurable features](JSON Features)
* [Custom handlers](Custom Handlers)

## Artifacts

Most commonly artifacts are accessed using Maven, via Maven 2 repositories.

* Group id: com.fasterxml.jackson.jr
* Artifact ids:
    * `jackson-jr-objects` (Basic databinding)
    * `jackson-jr-retrofit2` (Retrofit 2 Adapters)
    * `jackson-jr-stree` (Simple, read-only Tree Model)
    * `jackson-jr-all` (Uber-jar that contains all individual jars as well as repackaged `jackson-core` dependency)

New releases are done using [[Sonatype Maven repository | http://oss.sonatype.org/index.html]], from which they are automatically copied (with an hour of delay) to the [[Central Maven repository | http://repo1.maven.org/]].

Here are quick links to the central Maven repository for manual downloading:

* 2.8
    * Latest patch version: 2.8.5, released 14-Nov-2016
    * [jr-objects](http://repo1.maven.org/maven2/com/fasterxml/jackson/jr/jackson-jr-objects/2.8.5/jackson-jr-objects-2.8.5.jar)
    * [jr-retrofit2](http://repo1.maven.org/maven2/com/fasterxml/jackson/jr/jackson-jr-retrofit2/2.8.5/jackson-jr-retrofit2-2.8.5.jar)
    * [jr-stree](http://repo1.maven.org/maven2/com/fasterxml/jackson/jr/jackson-jr-stree/2.8.5/jackson-jr-stree-2.8.5.jar)
    * [jr-all](http://repo1.maven.org/maven2/com/fasterxml/jackson/jr/jackson-jr-all/2.8.5/jackson-jr-all-2.8.5.jar)
* 2.7
    * Latest patch version: 2.7.8, released 26-Sep-2016
    * [jr-objects](http://repo1.maven.org/maven2/com/fasterxml/jackson/jr/jackson-jr-objects/2.7.8/jackson-jr-objects-2.7.8.jar)
    * [jr-retrofit2](http://repo1.maven.org/maven2/com/fasterxml/jackson/jr/jackson-jr-retrofit2/2.7.8/jackson-jr-retrofit2-2.7.8.jar)
    * [jr-stree](http://repo1.maven.org/maven2/com/fasterxml/jackson/jr/jackson-jr-stree/2.7.8/jackson-jr-stree-2.7.8.jar)
    * [jr-all](http://repo1.maven.org/maven2/com/fasterxml/jackson/jr/jackson-jr-all/2.7.8/jackson-jr-all-2.7.8.jar)

Snapshots are available from Sonatype Snapshot repository:

```xml
<snapshotRepository>
  <id>sonatype-nexus-snapshots</id>
  <name>Sonatype Nexus Snapshots</name>
  <url>https://oss.sonatype.org/content/repositories/snapshots</url>
</snapshotRepository>
```
