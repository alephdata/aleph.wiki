## Missing tables

If running `aleph` commands gives you warnings about missing tables, you probably need to migrate your database to the lastest schema. Try: 

```
make upgrade
```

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

### Max file descriptors

If the error in your ES container contains:

```
elasticsearch_1 | [1]: max file descriptors [4096] for elasticsearch process is too low, increase to at least [65536]
```

Please see [the relevent ElasticSearch documentation for this issue](https://www.elastic.co/guide/en/elasticsearch/reference/current/file-descriptors.html).

### ElasticSearch read-only mode

When the host machine disk is over 90% full, ElasticSearch can decide to stop writes to the index as an emergency measure. To fix this, try the following: 

* Run `docker system prune` on the host machine
* Inside a `make shell`, run this CURL command: `curl -XPUT -H "Content-Type: application/json" http://elasticsearch:9200/_all/_settings -d '{"index.blocks.read_only_allow_delete": null}'`

### Try turning it off and on again 

If all else fails, you may just need to wait a little longer for the ES service to initialize before you run upgrade. Doing the following (after `make build`) should be sufficient:

1. `make shell`
2. Inside the aleph shell run `aleph upgrade`.
3. If that succeeds, in a new terminal run `make web` to launch the UI and API.

### Clearing parts of the redis cache

```bash
redis-cli --scan --pattern ocr:* | xargs redis-cli del 
redis-cli --scan --pattern aleph:authz:* | xargs redis-cli del 
redis-cli --scan --pattern aleph:metadata:* | xargs redis-cli del 
```
