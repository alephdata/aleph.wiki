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

# What queries

Looks like the harder part 

## Use case: African mining concessions

* Which company holds the most concessions across all datasets?
* Longest chains of ownership - 
* Can we track them back to Exhibit 21 structures, who is the BO?
* Can we make links to offshore datasets (PP, OL, BS, PA)?

## Use case: Moldovan linkages

* Small networks that have a large extent of control of Moldovan economy.
* Small networks connected to political actors (e.g. Parliament).
* Clusters within the larger economy
* Public contracts that connect to PEPs
* Public contracts that connect to the procurement blacklist

## Use case: PEPs and companies -- across all registers.

* Run all PEPs from EP & Aleph against all offshore registers and point
  out the ultimate children in an ownership chain.

## Use case: EU transparency data

* Show all advisory group member companies and persons that also 
  were awarded EU-wide contracts.
