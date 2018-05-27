_This page describes how to set up `aleph` for software development. Developer mode disables many security measures and it not meant to be used for internet-facing uses. [[Production deployment]] is needed instead._

## What is developer mode?

Developer mode is a docker configuration for `aleph` which makes it easy to do software development and debug the tool without having to install it's dependencies on your host machine. These are the features of developer mode:

* The code for the backend (api) server and the React frontend will automatically reload to reflect any changes you make in your working copy while the application is running.
* Both backend and frontend will operate in debug mode and give more verbose error messages when a problem occurs.
* The host machine's file system will be accessible from within aleph's docker container at `/host`.

Developer mode overrides the configuration file for `docker-compose`, using `docker-compose.dev.yml` instead of `docker-compose.yml`. This is done by wrapping most developer mode commands using `make`.

## Getting started

As a first step, check out `aleph` from GitHub:

```bash
# Use the SSH URL if you have commit access:
host$ git clone https://github.com/alephdata/aleph.git
host$ cd aleph/
```

Once the code is downloaded, find the file called `aleph.env.tmpl` in the base directory. This is a template of the configuration file. Make a copy of this file named `aleph.env` and define settings for your local instance. Check [[System configuration]] for more information regarding the available options.

Also, please execute the following command to allow ElasticSearch to map its memory:

```bash
host# sysctl -w vm.max_map_count=262144
```

With settings in place, you can use `make all` to set everything up and launch the web service. This is equivalent to the following steps:

1. `make build` to start the application and relevant services. You can leave this open to have access to the development logs.
2. `make upgrade` to run the latest database migrations and create/update any indexes.
3. `make web` to run the web-based API server and the user interface.

Open `http://localhost:8080/` in your browser to visit the web frontend.

If any of the above steps fail, refer to the [[Troubleshooting]] page for some common stumbling blocks and their fixes.

## Working in a shell

During development, you will need to run command-line operations for certain tasks. In order to do so, you will first need to enter the docker container of `aleph`. To do so, run: 

```bash
host$ make shell
# This will result in a root shell inside the container:
app# aleph --help
```

This will enter a docker container where the `aleph` shell command is available (see [[Usage]] for details). You can also access the host computers file system at `/host`. This means a file stored at `/tmp/bla.txt` on your computer can be found at `/host/tmp/bla.txt` inside the container.

## Users

For development purposes, you can quickly create a new user with the `aleph createuser` command, inside a shell:

```bash
app# aleph createuser --email="user@example.com" \
                      --name="Alice" \
                      --is_admin \
                      --password=123abc \
                      alice
```

If you pass an email address in the `ALEPH_ADMINS` environment variable (in your [[System configuration]]) it will automatically be made into an admin.

After running `createuser`, the newly created user's API key is printed, which you can use in the `Authorization` HTTP header of requests to the [[API]]. If you pass a password, you can use this email address and password to log into the web interface.


## Loading Sample Data

If you want to quickly get some sample data in your Alpeh instance you can use `crawldir` to index a small test data folder.

```bash
app# aleph crawldir /aleph/contrib/testdata
```

To also get a sample of (non-document) entity data, consider [[loading sanctions lists]].

## Running Tests

To run the tests, assuming you already have the `docker-compose` up and ready,
run:

```bash
host$ make test
```

This will create a new database and run all the tests.


## Building from a clean state

You can also build the Aleph images locally. This could be useful while working
on the Dockerfile changes and new dependency upgrades.

To build the image you can run `make build`, which will
build the `alephdata/aleph` image (this will generate a production ready image).

## See also

* [[System configuration]]
* [[Troubleshooting]]