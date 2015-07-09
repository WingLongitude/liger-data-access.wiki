#Liger-data-access

Data layer used by [Lontra Harvester](https://github.com/WingLongitude/lontra-harvester), [Canadensys](data.canadensys.net) and [SiBBr](http://gbif.sibbr.gov.br) data explorers.

The `liger-data-access` defines the database schema, tables, sequences etc. that support persistence using relational databases (PostgreSQL).

This database structure has as its goal to provide persistence layers to biodiversity related records based on the Dwc-A [Darwin Core Archive](http://rs.tdwg.org/dwc/). The Dwc-A is a set of records (occurrence or checklists), metadata( [Ecological Metadata File (EML)]( https://knb.ecoinformatics.org/#external//emlparser/docs/index.html) ) or other complementary data related packed in a `.zip` file.

Basically, these are the most important entities to be persisted:

* Publisher: Information about an institution that publishes biodiversity data grouped in `datasets`;
* Dwc-A Resource: An online available resource that possesses a dataset of records and metadata in the Dwc-A format;
* Resource Metadata: Metadata described in the EML file of the Dwc;
* Contact: Contact information related to publisher and resource information;
* Occurrence Raw: Information extracted in its `pure form` directly from the Dwc-A occurrence.txt records;
* Occurrence: Information processed and treated of some of the fields in the occurrence raw, as well as some complementary information;

Liger-data-access provides all scripts, DAO Objects, methods and classes required to perform operations on the data layer. More information on the [database structure](wiki/Database-Structure).

## Dependencies

* [Hibernate](http://hibernate.org) 4.3.7 Final
* [Spring](https://spring.io/) 4.0.9 RELEASE
* Jackson (jackson.codehaus.org/) 2.2.3
* [H2](http://www.h2database.com/) 1.3.176
* [Dwca-reader](https://github.com/gbif/dwca-reader) 1.18
* [Canadensys-core](https://github.com/Canadensys/canadensys-core) 1.8
* [JUnit](http://junit.org/) 4.11
* [PostgreSQL](https://www.postgresql.org/) 9.1+
* [Elastic search](http://www.elasticsearch.org/) 0.90.12