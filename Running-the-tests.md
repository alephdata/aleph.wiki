To run the test harness for ``aleph``, the application must use a PostgreSQL database and an ElasticSearch index which will be deleted and re-initialized during each test run. Make sure to set these up separately from the ones you plan to use during normal operation.

The test settings can be configured by making a copy of the ``test_settings.py.tmpl`` file to ``test_settings.py`` and editing it to match your local configuration. You must then set the environment variable ``ALEPH_TEST_SETTINGS`` to point to the absolute path of that settings file.

When the settings are available, run:

```bash
$ make test
```