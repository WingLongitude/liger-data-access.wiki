# Database
## Table/column naming convention
* Table and column names are lowercase.
* Table and column names use underscore (_) as word separator.
 * Darwin Core terms are exempted of this rule for practical reasons,
* If a column is named with a reserved word (class,order,...) the name must be prefixed with an underscore (_).
* If a table contains an identifier (id) column generated from a sequence, this column should be named `auto_id`.
* If a table contains a column pointing to another table, the name of this column should start with the name of the target table.

## Migration scripts
[Migration scripts](https://github.com/WingLongitude/liger-data-access/tree/master/script/migrations) are SQL files that allow to update the database schema to a more recent version. Those scripts need to be executed manually and may contains comments for additional informations.

# DAO
 * load method(s)
  * Allow to load models from identifier(s)
 * save method(s)
  * Allow to insert and update models
 * search method(s)
  * Allow to search and retrieve models
  * If the number of returned results can be large, implements a `searchIterator` function
 * delete method(s)

# Test
 * Use test classes directly with models and DAO calls, but beware of cached results. This tests alone may lead to passing JUnit tests but failing build tests.
 * Tests are run against an [H2](http://www.h2database.com/html/main.html) embedded(in-memory) database.
  * The schemas are created from the scripts defined in the resource folder (e.g. [occurrence scripts](https://github.com/WingLongitude/liger-data-access/tree/master/src/main/resources/script/occurrence)).
 * When testing insert/update/delete, use [JdbcTemplate](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/jdbc/core/JdbcTemplate.html) to test against the test database directly and bypass Hibernate. This will ensure we are not testing cached values that could lead to incorrect assertions.
 * Remember that the same database will be used for all the tests.
  * It is best to clear tables before insertions and after the tests, or you might get results from another test.
  * Never rely on a specific value of a field filled by a sequence (`auto_id`), other tests could use the sequence making its value unpredictable.
  * In the case of tables with dependencies such as foreign keys, remember that the order of the clearing of the tables matters. Ex.: ResourceInformationModel 1..* ResourceContactModel, delete first the resource_contact table and after the resource_information