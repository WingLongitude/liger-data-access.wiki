**Occurrence tables**

Occurrence tables are organized into 2 different schemas: the 'public' and the 'buffer' schemas. The 'public' schema contains all publicly visible data. Tables in the 'buffer' schema are used while preparing, processing and validating data. Their contents are migrated to tables in the 'public' schema at the completion of a successful harvesting and indexing routine. May the processing or validation fail, only the 'buffer' schema will be affected leaving the 'public' schema untouched and safe to be consumed without having lost integrity.

**Management tables**

To manage the different resources, the harvester's default implementation uses 3 tables. The `dwca_resource` table contains known resources. The `publisher` table keeps record of the publisher concept, representing the institution that published a resource. The `dwca_resource` table relates to the `publisher` table by the `publisher_fkey` field it possesses. 

The `import_log` table is used for information purposes but could eventually be used with the IPT RSS feed to trigger harvest events.