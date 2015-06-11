Liquibase
===========================

To be able to keep track of the database changes through time and ease the migration processes, we are using [Liquibase](http://www.liquibase.org/download/).

##Liquibase ChangeLog scripts:

You'll find the liquibase scripts in `/src/main/resources/scripts/liquibase`.

-    **Before continuing, be shure to have already set up a [postgres environment](https://github.com/WingLongitude/liger-data-access/wiki/PostgreSQL-Setup).**

##Liquibase starting point
In order to start using liquibase, we need to define a fixed version of the database schema that will be used as a reference schema. From this starting point, we get the current version of the schema by applying all changes from the **bufferChangeLogFile-master.xml** and **publicChangeLogFile-master.xml**.

-    **Please notice that the order you execute the scripts is relevant. For instance, buffer schema makes reference to public schema tables, therefore you must execute the scripts to build the public schema before trying to build the buffer schema.**

### Using SQL script
You can set the starting point of the database schema using a SQL script as currently done in `changeLogFile-initial.xml`.

### Using 'generateChangeLog' to create the changeLogFiles
It is possible to us liquibase command line tool, with the **generateChangeLog** parameter, to generate a picture of the current state of the database, for example:

```liquibase --driver={DRIVER} --classpath="/{pathToJar}/{JAR.jar}" --url="jdbc:postgresql://{ADDRESS}:{PORT}/{DATABASE}" --changeLogFile={pathToLogFile} --username={USERNAME} --password={PASSWORD} generateChangeLog```

This is going to generate a changeLogFile that should be equivalent to your whole database generation .sql script. So, it will probably be a big file, with lots of changeSets. After this point, the next changeSets you write to the changeLogFile should reflect only the new changes added, from the previous state to the next one. This means that after the first changeLogFile, the next changeLog files will probably be smaller.

##Applying changes

To apply changes added to a changeLogFile, you should use liquibase command line tool with the **update** parameter, for example:

```liquibase --driver={DRIVER} --classpath="/{pathToJar}/{JAR.jar}" --url="jdbc:postgresql://{ADDRESS}:{PORT}/{DATABASE}" --changeLogFile={pathToLogFile} --username={USERNAME} --password={PASSWORD} update```

Real example:

```liquibase --driver=org.postgresql.Driver --classpath="/opt/liquibase/lib/postgresql-9.2-1004-jdbc4.jar" --url="jdbc:postgresql://localhost:5433/dataportal" --changeLogFile=./publicChangeLogFile-master.xml --username=postgres --password=password update```
 
## Buffer schema

To provide support for both buffer and public schemas, we've chosen to manage two different changeLogFiles, one for each: **publicChangeLogFile-master.xml** and **bufferChangeLogFile-master.xml**. 

In order to generate and update each one separately, it is required that you use the 
`--defaultSchemaName=buffer` and `--contexts=buffer`
parameter in the liquibase command line tool, when you want to execute operations on the buffer schema. The parameter is not required for public schema, the default one.

### Mark logChanges as 'ran'
The option `changelogSync` from the command line allows to tell liquibase to set all change sets as 'ran' in order to not apply changes that were already applied (e.g. applied by hand).

## Help
More information in [Liquibase's official site](http://www.liquibase.org).