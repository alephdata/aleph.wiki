One of `aleph’s` core features is loading data from structured datasets, such as company registries, government databases or lists of persons of interest. These datasets often exist in a tabular form, for example as a set of database relations.

In order to make it easier for the users of `aleph` to browse and search this data, entity mappings convert this tabular form into a graph that describes entities - such as companies or people - and their relationships - such as ownership or family ties. To perform this translation, the tabular source data needs to be mapped to a built-in [[Entity graph model]], which describes the different types of entities available to the system, and their respective properties (such as names, addresses, registration numbers, dates).

Aleph has a YAML file syntax to represent the database operations and field translations necessary to map source data in this way.

Some [example mappings](https://github.com/alephdata/aleph/tree/master/mappings) are bundled with the `aleph` package.

## Loading a mapping

Mappings can be loaded from within a container shell with the following command:

```bash
aleph bulkload </path/to/yaml/file.yaml>
```

## Mapping file structure

A mapping consists of information identifying the datasets, their sources, their types, and possible access information, and a list of database queries. 

```yaml
<mapping name>:
  label: <the dataset or sets being mapped>
  info_url: <source url, if available>
  category: <the type--company, land, etc.--of entities being loaded>
  roles:
    - <user roles>
    - ...
  queries:
    ...
```

- `<mapping name>`: A string to identify this mapping. Is used with `aleph bulkload` to load entities from a set of tables.
- `label`: The name of the source.
- `info_url`: The source url.
- `category`: What kind of record the source provides (company, land, etc.)
- `roles`: User roles that are permitted to access this information. When no credentials are required, ‘guest’ suffices.
- `queries`: The database operations that construct entities and links from DB records.

## Mapping SQL queries

A basic query specifies an entity to build out of the data in a given table. We can extend this operation by adding additional tables and filters, and by identifying links between different entities. Entities and links have schemas specified the [[Entity graph model]] (such as Entity, LegalEntity, Company, Directorship, etc.) that provide structure for the objects and relations that we're interested in loading.

A query has the following form:

```yaml
- database: <database uri>
  tables:
    - table: <table>
      alias: <table alias>
    - ...
  (joins:)
    - left: <table or alias>.<column>
      right: <table or alias>.<column>
    - ...
  (filters/filters_not:)
    - <table>.<column>: <value>
    - ...
  (where/where_not:)
    - <table>.<column> <SQL predicate> <value>
  entities:
    <entity name>:
      schema: <schema type>
      keys:
        - <table>.<column>
        - ...
      properties:
        <property name>:
          column: <table>.<column>
          (literal:) <string>
          ...
```

Note that `-` is interpreted as an item in a list. Tables, keys, joins, and filters can all be referred to in the singular if only one item is needed (i.e. `table: <table name>`) without `-`.

* ``<database uri>``: A database connection string. Example: `postgresql://user:pass@postgres/database`
* ``<csv_url>``: Alternative to SQL database, requires a well-formatted CSV file. Supported protocols: http, https
* ``tables`` (SQL mode only): A table or list of tables with (optional) aliases.
* ``joins`` (SQL mode only): Join(s) to perform (note that under the hood, this is a `WHERE a = b` operation; may change in the future) (optional).
* ``<filters>``/``<filters_not>``: Filter by column values (optional).
- ``<where>``/``<where_not>`` (SQL mode only): Filter by SQL where statement (optional).
- ``entities``:
  - ``schema``: An entity schema as found in [[Entity graph model]].
  - ``keys``: Values to use for a unique identifier (sha1 digest of properties).
  - ``properties``: Entity properties, as specified by the chosen schema.
    - ``<property>``: Name of a schema property defined for the given entity schema
      - ``column``: Specifies a column value to use.
      - ``literal``: Or you may provide a literal string value to use (optional).

## Notes for making a good mapping (chill the join)

Mappings are *not* intended to perform expensive cleanup operations. Data should be reasonably structured and indexed where necessary. This also means keeping queries reasonable. In general, when linking, it's best practice to fully specify entities in their own queries, and then to join them using a skeleton representation. That means that rather than do this

```yaml
- database: some://database/uri
  tables:
    - first_table
    - second_table
  joins:
    - left: first_table
      right: second_table
  entities:
    first_entity:
      schema: LegalEntity
      keys:
        - first_table.name
        - first_table.address
        - first_table.id_number
      properties:
        name:
          column: first_table.name
        address:
          column: first_table.address
        idNumber:
          column: first_table.id_number
    second_entity:
      schema: LegalEntity
      keys:
        - second_table.name
        - second_table.address
        - second_table.id_number
      properties:
        name:
          column: second_table.name
        address:
          column: second_table.address
        idNumber:
          column: second_table.id_number
```

we prefer

```yaml
- database: some://database/uri
  tables:
    - first_table
  entities:
    first_entity:
      schema: LegalEntity
      keys:
        - first_table.name
        - first_table.address
        - first_table.id_number
      properties:
        name:
          column: first_table.name
        address:
          column: first_table.address
        idNumber:
          column: first_table.id_number
- database: some://database/uri
  tables:
    - second_table
  entities:
    second_entity:
      schema: LegalEntity
      keys:
        - second_table.name
        - second_table.address
        - second_table.id_number
      properties:
        name:
          column: second_table.name
        address:
          column: second_table.address
        id_number:
          column: second_table.id_number

- database: some://database/uri
  tables:
    - first_table
    - second_table
  entities:
    first_entity:
      schema: LegalEntity
      keys:
        - first_table.name
        - first_table.address
        - first_table.id_number
     properties:
       name:
   column: first_table.name    
   second_entity:
     schema: LegalEntity
     keys:
       - second_table.name
       - second_table.address
       - second_table.id_number
     properties:
       name:
         column: second_table.name
```

In order to avoid key collision, it's also best to specify several key columns containing identifying information (like name, address, and id_number above).
