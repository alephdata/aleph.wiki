**SQL loading was removed in Aleph 1.1 to make place for future graph loaders which will have much the same purpose. If you need to load SQL data as documents, the code can be restored into a plugin upon request.**

``aleph`` comes with a built-in method to import data from a SQL database, either by reading whole tables or the output of specific, pre-defined queries. In order to work with ``aleph's`` document pipeline, this process actually generates CSV files, which are then loaded into the system.

To configure the ``crawlsql`` command, you must create a query specification as a YAML file. This will contain information regarding the database connection, source tables and queries and additional metadata.

```yaml
# This can also be an environment variable, e.g. $DATABASE_URI
url: "postgresql://user:pass@hostnmae/database_name"
sources:
    my_collection_foreign_id:
        label: "Collection Label"
        # Specify metadata common to all documents from this source:
        meta:
            countries: ['de']
            languages: ['de']
        queries:
            my_document_foreign_id:
                table: my_source_table
                # Metadata specific to this document/query:
                meta:
                    title: "Whatever this table is about"
                    keywords:
                    	- stuff
                    	- misc
                # Do not include some of the columns:
                skip:
                  - id
                  - code
                  - sequence
            
            another_document_foreign_id:
          	   tables:
          	     - my_person_table
          	     - my_address_table
          	   joins:
          	   	  # It does not matter which is left or right
          	     - left: my_person_table.home_address_id
          	       right: my_address_table.id
          	   meta:
          	       title: "Query joined from two tables"
          	   skip:
          	       # requires qualified names now:
          	       my_person_table.home_address_id
```

Of course, you need to make sure that the docker container running the aleph import commands will be able to connect to the given database URI. You can run the following command to begin the import:

```bash
$ docker-compose run worker /bin/bash
root@worker# aleph crawlsql /path/to/spec.yml
```