One of the key features of ``aleph`` is its ability to cross-reference imported documents and databases with the names of entities of interest, such as politicians or companies. While you can use the application itself to manage such collections, it may be useful to bootstrap the database using data from international sanctions and police search lists. Such data is provided by [OpenNames](http://pudo.org/material/opennames/) and can be imported in bulk:

```bash
$ docker-compose run worker /bin/bash
root@worker# aleph crawl opennames
```

Please note that importing entity collections requires re-indexing documents that match the given entity search terms. If you already have documents indexed, expect a significant amount of background activity following the import of the OpenNames collections.
