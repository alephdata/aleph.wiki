_This page details how to set up `aleph` in production mode. If you plan to change the source code or quickly test the software, you may wish to use the [[Developer setup]] instead._

The `aleph` package is distributed as a set of Docker containers, which can be run on any server that meets the following criteria:

* 8GB (or more) of RAM. While the software will start with much less, we advise providing ample main memory for ideal performance.
* A working install of [Docker](https://www.docker.com/) and `docker-compose`. See below for information on not using Docker. 
* An internet connection to download and install the package.

## Getting started

To begin a production deployment, check out a tagged version of Aleph from GitHub:

```bash
host$ git clone https://github.com/alephdata/aleph.git
host$ cd aleph/
host$ git checkout 2.0.0  # or the latest stable tag
```

With the tag checked out, find the file called `aleph.env.tmpl` in the base directory. This is a template of the configuration file. Make a copy of this file named `aleph.env` and define settings for your local instance. Check [[System configuration]] for more information regarding the available options.

NB. `aleph` is built to use Amazon Web Services Simple Storage Service in production mode. To use AWS, you will need to set the `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`. Amazon SQS is supported for task queueing, but has proven to be slow by comparison to RabbitMQ.

Once you are happy with your configuration, execute the following command to allow ElasticSearch to map its memory:

```bash
host# sysctl -w vm.max_map_count=262144
```

Finally, you can boot the docker-compose environment:

```bash
host$ docker-compose up -d
```

This will run `aleph` and its dependencies in detached mode. You can shut down the system at any time by issuing the following command:

```bash
host$ docker-compose down
```

Before `aleph` can process any requests or data, you need to make sure it sets up the database and search index correctly by executing an upgrade:

```bash
host$ docker-compose run --rm shell aleph upgrade
```

While the system is running, it will bind to to port `8080` of its host machine and accept incoming connections. You can check that the system is functional with a curl request:

```bash
host$ curl http://localhost:8080/api/2/statistics
```

If your servers firewall configuration allows it, you can now also open `http://localhost:8080` in your browser and use the web interface to navigate the application.

See also:

* [[Troubleshooting]]
* [[Usage]]

## Upgrading

Aleph does perform updates and database migrations automatically. You will have to pull new docker images or check out the latest version using Git in order to fetch the latest product version. Once you have the latest version, you can run the command bellow to upgrade the existing installation (i.e. apply changes to the database model or the search index format). In production mode, you may want to perform a backup before running an upgrade.

```bash
host$ docker-compose run --rm shell aleph upgrade
```

## Not Using Docker

It is strongly suggested that you use Docker to run `aleph`. If you decide to not use it, you will have to provide all package dependencies and services by hand and change the configuration file accordingly. The development team will close GitHub issues regarding non-Docker deployments if they don't contain sufficient evidence of independent problem-solving attempts.

For a full list of system dependencies please review the [`alephdata/platform`](https://github.com/alephdata/platform/blob/master/Dockerfile) image.
