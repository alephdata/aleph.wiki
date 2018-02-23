Aleph requires a couple of services in order to operate. To make it easier
for development and deployments it uses Docker containers. Below you will find
the installation steps on how to install Aleph locally for development and
production environment.

* [[Developer setup]]
* [[Production deployment]]
* [[System configuration]]
* [[Troubleshooting]]

## Prerequisites

Before we continue, you will need to have Docker and `docker-compose` installed. Please refer to their manual to learn how to set up [Docker](https://docs.docker.com/engine/installation/) and [docker-compose](https://docs.docker.com/compose/install/).

You will also need to adapt a configuration file and may want to provide some credentials for various external services. This includes the OAuth credentials to allow Google users to login to Aleph and an email server credentials. Email server support is optional for development purposes.

Inside the same repository you will find a file called `aleph.env.tmpl`. This is a template of the configuration file. Make a copy of this file named `aleph.env` and define settings for your aleph instance. Check [[System configuration]] for more information regarding the available options.
