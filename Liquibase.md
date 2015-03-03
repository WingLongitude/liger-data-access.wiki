Liquibase
===========================

To be able to keep track from database changes through time and ease the migration processes, we started using [Liquibase](http://www.liquibase.org/download/).

In addition, one is required to manually reflect changes on the database scripts under 

**src/main/resources/scripts/occurrence**

##Liquibase ChangeLog scripts:

```You'll find the scripts in /src/main/resources/scripts/liquibase```

##Applying changes

To apply changes added to a changeLogFile, you should use liquibase command line tool, for example:

```liquibase --driver={DRIVER} --classpath="/{pathToJar}/{JAR.jar}" --url="jdbc:postgresql://{ADDRESS}:{PORT}/{DATABASE}" --changeLogFile={pathToLogFile} --username={USERNAME} --password={PASSWORD} update```

Real example:

```liquibase --driver=org.postgresql.Driver --classpath="/opt/liquibase/lib/postgresql-9.2-1004-jdbc4.jar" --url="jdbc:postgresql://localhost:5433/dataportal" --changeLogFile=./publicChangeLogFile.xml --username=postgres --password=password update```
 
More information in [Liquibase's official site](http://www.liquibase.org).