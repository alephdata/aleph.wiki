

This started off as an external spike project, ``leadgraph``, but the core functionality is now integrated into ``aleph``. See also: [[Entity graph model]]

The purpose of this function is to add structured graph data - such as company registries, contract or concessions info, or financial transactions to the graph database backing aleph. It will then make this graph data available as recommendations and through the scene editor. 

Medium-term, the intention is to make the mappings used by this component into user-editable parts of the aleph interface, such that any tabular data uploaded can be woven into the graph.

# Mapping file

```yaml
## Database configuration URL:
# Can also be defined as DATABASE_URI in the environment.
database: postgresql://localhost/database

## Destination collection configuration:
collection: my_collection_foreign_id
```
