Aleph's functionality can be extended via a system of plug-ins which are small Python modules. 

Plugins can be located both within the main aleph code base, or in an external Python module. They are registered and activated using a distutils entrypoint:

```python
from setuptools import setup, find_packages

setup(
    name='aleph_occrp',
    version='0.2',
    [...]
    entry_points={
        'aleph.init': [
            'occrpext = aleph_occrp:register'
        ]
        'aleph.crawlers': [
            'my_crawler = aleph_occrp.my_crawler:CrawlerClass'
        ]
    }
)
```

See the [main setup.py](https://github.com/pudo/aleph/blob/master/setup.py) for a real example.

The supported entry points include:

* ``aleph.init``, for simple functions to be executed upon system startup.
* ``aleph.crawlers``, for [[Crawlers]]
* ``aleph.ingestors`` to support additional file type imports.
* ``aleph.analyzers``, which are run to extract structured metadata from documents after they have been imported.

## Signals

TODO document beaker events.

## Custom SCSS

An additional configuration option, ``CUSTOM_SCSS_PATH``, can be used to specify the path to a SCSS file which will be imported into the application upon start. The given path must be  absolute, or relative to the run-time location of ``aleph``.
