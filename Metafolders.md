Metafolders are a mechanism to store a set of documents before importing them into ``aleph``. It's benefit is storing metadata (see above) alongside the actual files that are to be imported, while separating ``aleph`` from previous workflow stages (e.g. the scraping of a web site). Metafolders can be generated using the Python [metafolder](https://github.com/pudo/metafolder) library, and the [krauler](https://github.com/pudo/krauler) web crawling/scraping tool.

### Loading data from a metafolder

Metafolders can be used to bulk-import many documents while retaining relevant metadata. It is important for [metafolder](https://github.com/pudo/metafolder) items  imported into ``aleph`` to include information on the document source which they are to be associated with. Thus, the minimal metadata for a metafolder item would look something like this:

```json
{
	"title": "Document title (not required)",
	"collection": {
		"label": "The Banana Republic Leaks",
		"foreign_id": "banana:republic"
	}
}
```

Of course, other metadata (such as title, summary, languages, file types, etc.) can be included as well. Once these basic criteria are met, the import can be started via:

```bash
$ docker-compose run worker /bin/bash
root@worker# aleph metafolder /srv/data/my_meta_folder
```

#### Generating metafolders

Metafolder is a format developed for aleph, and thus there's a lack of applications creating them. The Python [metafolder API](https://github.com/pudo/metafolder) is easy to use in more specific scripts. It can be used in scrapers and data cleaning scripts.
