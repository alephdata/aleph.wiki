We're doing this via `ingestors` ([src](https://github.com/alephdata/ingestors)), a Python package that generates the metadata and body forms which `aleph` understands.

Some open questions:

* Can we somehow make this run via a networked API?
  * This is not trivial because the extractor needs to work recursively, i.e. it will ingest a ZIP file and then spawn ingestors for each of the files and folders in that ZIP file. This would not work within a purely REST-based model very easily.
* Should we use Apache Tika via HTTP as a fall-back option for unsupported formats.
* See also: [Tika's format list](https://tika.apache.org/1.14/formats.html)