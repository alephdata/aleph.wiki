One of the key features of ``aleph`` is its ability to cross-reference imported documents and databases with the names of entities of interest, such as politicians or companies. While you can use the application itself to manage such collections, it may be useful to bootstrap the database using data from international sanctions and police search lists. Such data is provided by [OpenSanctions.org](http://opensanctions.org) and can be imported in bulk (in a [[Developer setup]] shell):

```bash
app# cd /aleph/mappings/opensanctions
app# make
```

The sanctions list data will be made public by default and provides a nice set of reference data for further analysis.