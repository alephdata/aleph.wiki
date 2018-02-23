`aleph's` user-facing features are available through the web interface. Data loading and other maintenance operations, however, can also be performed via command line tools. The chapters below explain many of the available commands and features. If you are confused by the vocabulary, have a look at our [[glossary]].

## Crawling data

One way to get the data into Aleph is to provide files and folders it can crawl and load the content to the database.

### API-based document import

For [[production deployment]], imports can be coordinated remotely using the [[alephclient]] command-line tool. `alephclient` can be installed independently of the server software and includes a `crawldir` command which will recursively submit the contents of a folder to the `aleph` [[API]].

### Local document import

Aleph provide a command-line tool to process all the files and folders using an input path. Some files such as archives (ZIP packages or tar files) will be treated as as _virtual_ folders and all their content will be imported under its name.

It is important to note that this method of loading data provides very limited ways of including metadata (ex.: document titles, source URLs or document languages).

To use this tool, run

```bash
docker-compose run app python aleph/manage.py crawldir <DIRECTORY|FILE PATH>
```

optional `crawldir` parameters:

* `-f, --foreign_id COLLECTION_IMPORT_ID` look up the import id in the settings tab of a collection
* `-c, --country COUNTRY`
* `-l, --language LANGUAGE`

It is important to mention that importing the same directory multiple times will not duplicate the source files as long as the base path of the crawl is identical. The base path of the file is used to identify the document source.

### From SQL and CSV

See [[Entity mappings]] for information about how to load structured data from SQL databases or CSV files.
