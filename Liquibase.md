Liquibase
===========================

To be able to keep track from database changes through time and ease the migration processes, we started using [Liquibase](http://www.liquibase.org/download/).

In addition, one is required to manually reflect changes on the database scripts under 

**src/main/resources/scripts/occurrence**

##Liquibase ChangeLog scripts:

```You'll find the liquibase scripts in /src/main/resources/scripts/liquibase```

##Starting Liquibase on an already existing database

To start managing an existing database with Liquibase, there are some strategies. We chose to simply generate an initial changeLogFile that describes the current state of the whole database, related to the moment it will start being managed by Liquibase.

To do this, you should use liquibase command line tool, with the **generateChangeLog** parameter, for example:

```liquibase --driver={DRIVER} --classpath="/{pathToJar}/{JAR.jar}" --url="jdbc:postgresql://{ADDRESS}:{PORT}/{DATABASE}" --changeLogFile={pathToLogFile} --username={USERNAME} --password={PASSWORD} generateChangeLog```

This is going to generate a changeLogFile that should be equivalent to your whole database generation .sql script, so it probably be a big file, with lots of changeSets. After this point, the next changeSets you write to the changeLogFile should reflect only the new changes added, from the previous state to the next one. This means that after the first changeLogFile, the next ones will probably be smaller.

##Applying changes

To apply changes added to a changeLogFile, you should use liquibase command line tool with the **update** parameter, for example:

```liquibase --driver={DRIVER} --classpath="/{pathToJar}/{JAR.jar}" --url="jdbc:postgresql://{ADDRESS}:{PORT}/{DATABASE}" --changeLogFile={pathToLogFile} --username={USERNAME} --password={PASSWORD} update```

Real example:

```liquibase --driver=org.postgresql.Driver --classpath="/opt/liquibase/lib/postgresql-9.2-1004-jdbc4.jar" --url="jdbc:postgresql://localhost:5433/dataportal" --changeLogFile=./publicChangeLogFile.xml --username=postgres --password=password update```
 
## Buffer schema

To provide support for both buffer and public schemas, we've chosen to manage two different changeLogFiles, one for each: **publicChangeLogFile.xml** and **bufferChangeLogFile.xml**. 

In order to generate and update each one separetly, it is required that you use the 
`--defaultSchemaName buffer` 
paramenter in the liquibase command line tool, when you want to execute operations on the buffer schema. The parameter is not required for public schema, the default one.

More information in [Liquibase's official site](http://www.liquibase.org).