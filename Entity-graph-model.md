`aleph` defines a data model for entities, such as companies, people, directorships, bank accounts etc. The goal of this model is to provide an expressive way to store imperfect data within the tool, not to perfectly model reality.

The entities defined in this model are purely virtual, they are not reflected in database tables. They are defined in the [followthemoney](https://github.com/alephdata/followthemoney) Python package, which has its own [documentation](https://alephdata.github.io/followthemoney/).

While this model can be changed for a new deployment of Aleph, some basic entity types - such as `Thing`, `Document` (and it's sub-types) should be left unmodified because they are referenced from the `aleph` code base.
