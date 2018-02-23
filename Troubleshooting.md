
## Debugging ElasticSearch

Most problems arise when the ElasticSearch container doesn't startup properly, or in time. If `upgrade` fails with errors like `NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7fb11b6ab0d0>: Failed to establish a new connection: [Errno 111] Connection refused` this is what happened.

You can find out specifically what went wrong with ES by consulting the logs for that container:

```
docker-compose -f docker-compose.dev.yml logs elasticsearch
```

You will almost certainly need to run the following before you build:

```
sysctl -w vm.max_map_count=262144
```

Or to set this permanently, in `/etc/sysctl.conf` add:

```
vm.max_map_count=262144
```

If the error in your ES container contains:

```
elasticsearch_1 | [1]: max file descriptors [4096] for elasticsearch process is too low, increase to at least [65536]
```

Please see [the relevent ElasticSearch documentation for this issue](https://www.elastic.co/guide/en/elasticsearch/reference/current/file-descriptors.html).

If all else fails, you may just need to wait a little longer for the ES service to initialize before you run upgrade. Doing the following (after `make build`) should be sufficient:

1. `make shell`
2. Inside the aleph shell run `aleph upgrade`.
3. If that succeeds, in a new terminal run `make web` to launch the UI and API.
