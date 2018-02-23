_This page details how to set up `aleph` in production mode. If you wish to change the source code or quickly test the software, you may wish to use the [[Developer setup]] instead._

Aleph runs on PostgreSQL and ElasticSearch along with a couple of system tools like ImageMagick, Tesseract. For a full list of system dependencies please review the [`alephdata/platform`](https://github.com/alephdata/platform/blob/master/Dockerfile) docker image.

If you decide to not use Docker compose, you will have to provide all these dependencies and services and change the configuration file accordingly. 

Finally, aleph is optimised to use certain Amazon Web Services Simple Storage Service for storage in production mode. To use AWS, you will need to set the `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in the [[System configuration]]. Amazon SQS support is available for task queueing, but has proven to be very slow by comparison to RabbitMQ.

### Upgrading

Aleph does perform updates and database migrations automatically. You will have to pull new docker images or check out the latest version using Git in order to fetch the latest product version. Once you have the latest version, you can run the command bellow to upgrade the existing installation (i.e. apply changes to the database model or the search index format). In production mode, you may want to perform a backup before running an upgrade.

```
make upgrade
```

## Configuration

Most of the Aleph configuration is handled via a set of environment values, which are read by Aleph inside of docker. They are set using the ``aleph.env`` file, and can be edited locally. See [[System configuration]] for more information.
