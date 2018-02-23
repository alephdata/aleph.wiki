
## Production deployment

Aleph runs on PostgreSQL and ElasticSearch along with a couple of system
tools like ImageMagik, Tesseract. For a full list of system dependencies
please review the [`aleph_base` Dockerfile](https://github.com/alephdata/aleph/blob/master/Dockerfile).

If you decide to not use Docker compose, you will have to provide all these
dependencies and services and change the configuration file accordingly.
An application only Docker image is also available at
[`alephdata/aleph`](https://hub.docker.com/r/alephdata/aleph/).

Finally, aleph is optimised to use certain Amazon Web Services Simple Storage Service for storage in production mode. To use AWS, you will need to set the AWS key ID (`AWS_ACCESS_KEY_ID`) and access key (`AWS_SECRET_ACCESS_KEY`) in the [[System configuration]]. Amazon SQS support is available for task queueing.

### Upgrading

Aleph does perform updates and database migrations automatically. You will have to pull new docker images or check out the latest version using Git in order to fetch the latest product version. Once you have the latest version, you can run the command bellow to upgrade the existing installation (i.e. apply changes to the database model or the search index format). In production mode, you may want to perform a backup before running an upgrade.

```
make upgrade
```

## Configuration

Most of the Aleph configuration is handled via a set of environment values, which are read by Aleph inside of docker. They are set using the ``aleph.env`` file, and can be edited locally. See [[System configuration]] for more information.
