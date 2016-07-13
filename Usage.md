End-users will use ``aleph`` via the web-based user interface, which is not covered here as it should be self-explanatory. In order to load data, delete loaded documents or perform other maintenance, though, command line tools are provided. These include several different methods of loading data from source directories, the web, or a SQL database.

When using ``docker``, the commands below should be run from within an instance of the ``worker`` container. An instance can be launched using the following command, which will result in a root shell inside the container:

```bash
$ docker-compose run worker /bin/bash
```

### Further usage

* [[Glossary]]
* [[Crawling files and directories]]
* [[Crawling data from SQL]]
* [[Loading Sanctions Lists]]
* [[Metafolders]]
* [[Coding crawlers]]
* [[Maintenance]]
