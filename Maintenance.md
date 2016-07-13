``aleph`` includes a set of command to perform a set of other maintenance operations. For starters, an admin can list all collections currently registered in the system:

```bash
$ docker-compose run worker /bin/bash
root@worker# aleph collections
```

To delete all documents in a given collection, as well as the collection itself, run:

```bash
$ docker-compose run worker /bin/bash
root@worker# aleph flush collection_foreign_id
```

If you want to re-analyze or re-index all documents that are part of a given collection, run:

```bash
$ docker-compose run worker /bin/bash

# Perform analysis (i.e. entity extraction, language detection) and index:
root@worker# aleph analyze -f collection_foreign_id

# Re-index only:
root@worker# aleph index -f collection_foreign_id
```

Finally, a pleasantly-named command is provided to delete and re-construct both the entire database and the search index. This will delete all the table in the configured database, so be very careful with using this script.

```bash
$ docker-compose run worker /bin/bash
root@worker# aleph evilshit
```