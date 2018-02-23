Inside the Aleph repository you will find a `Dockerfile` and a `docker-compose.dev.yml` files. These are used to build a container with the application and start the relevant services.

You can use `make all` to set everything up and launch the web service. This is equivalent to:

1. `make build` to start the application and relevant services. You can leave this open to have access to the development logs.
2. `make upgrade` to run the latest database migrations and create/update any indexes.
3. `make web` to run the web-based API server and the user interface.
4. Open `http://localhost:8080/` in your browser to visit the application.

Your repository is mounted inside the docker container under the name `aleph_app`. You can access these services anytime by running `make shell`.

## Users

For development purposes, you can quickly create a new user with the `aleph createuser` command, inside a shell (`make shell`):

```
aleph createuser --email="user@example.com" --name="Alice" --is_admin --password=123abc userid123
```

If you pass an email address in the `ALEPH_ADMINS` environment variable (in your `aleph.env` file) it will automatically be made admin.

The user's API key is returned, which you can use in the `Authorization` HTTP header of requests to the API.

If you pass a password, you can use this email address and password to log into the Web UI.

## Loading Sample Data

If you want to quickly get some sample data in your Alpeh instance you can use `make shell` to run Aleph's crawldir on the `docs` directory.

    aleph crawldir docs

## Running Tests

To run the tests, assuming you already have the `docker-compose` up and ready,
run `make test`.

This will create a new database and run all the tests.

The test settings can also be configured by making a copy of the
`test_settings.py.tmpl` file to `test_settings.py` and editing it to
match your configuration. You must then set the environment
variable ``ALEPH_TEST_SETTINGS`` to point to the absolute path of that
settings file.

## Building from a clean state

You can also build the Aleph images locally. This could be useful while working
on the Dockerfile changes and new dependency upgrades.

To build the image you can run `make build`, which will
build the `alephdata/aleph` image (this will generate a production ready image).

## See also

* [[System configuration]]
* [[Troubleshooting]]