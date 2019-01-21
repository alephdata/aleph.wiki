_This page describes how to upgrade a production instance of `aleph`. This assumes that you already have a `aleph` instance running without any issues._
# In general
Aleph does not perform updates and database migrations automatically. (Except for the Kubernetes setup, which does it as a job) Once you have the latest version, you can run the command bellow to upgrade the existing installation (i.e. apply changes to the database model or the search index format). In production mode, you may want to perform a backup before running an upgrade.

```host$ docker-compose run --rm shell aleph upgrade```


## Note for Docker
You will have to pull new docker images or check out the latest version using Git in order to fetch the latest product version.

# Version specific notes

## Upgrading to Aleph 2.3.5 from 2.3.4
If you are running on Kubernetes without Helm, upgrade all image versions which are currently 2.3.4 to 2.3.5.

## Upgrading to Aleph 2.3.4 from 2.3.3 and older
If  your instance is running on Kubernetes with Helm support, Helm has now become available here: https://github.com/alephdata/aleph/tree/master/platform/helm

If you are running on Kubernetes without Helm, upgrade all image versions to 2.3.4, except for the index container "elasticsearch", which should get the image ```alephdata/aleph-elasticsearch:6```.