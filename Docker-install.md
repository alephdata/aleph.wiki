It is strongly recommended to deploy the package in a containerized setup via ``docker`` and ``docker-compose``. Please follow the relevant documentation on [installing docker-compose](https://docs.docker.com/compose/install/).

You will also need to set up a Google OAuth web application at their [developers console](https://console.developers.google.com/), and make sure to configure the OAuth callback URL to be ``http(s)://your-install/api/1/sessions/callback``. If you prefer not to use Google OAuth, see [[Custom OAuth]].

Finally, ``aleph`` is optimized to utilise certain aspects of [Amazons AWS](https://aws.amazon.com). By default, it will try to create a bucket for the application's data, and make use of Amazon SQS for task queueing. If you wish to use AWS, you will need to set the AWS key ID and access key in the configuration file. Alternatively, plain file system storage and RabbitMQ can be used to avoid AWS. (See [#53](https://github.com/pudo/aleph/issues/53) on using RabbitMQ)

```bash
$ mkdir -p /srv && cd /srv
$ git clone git@github.com:pudo/aleph.git
$ cd aleph
$ cp aleph.env.tmpl aleph.env
# edit the environment settings
$ docker-compose up -d
$ docker-compose run worker /bin/bash
# init the database (this will also delete it, hence the name):
root@worker# aleph init
# if you run into errors due to pre-existing DB objects, try:
# WARNING: this will delete all of your DB and ElasticSearch index.
root@worker# aleph evilshit
```

This will launch containers for PostgreSQL and ElasticSearch as well as for the applications front- and backend. The application should become available at ``http://localhost:13376``. You can proxy this port to the public web, or install an HTTP cache to retain static assets (make sure to set ``CACHE = True`` in the settings file. See [[Configuration]] for details on the available configuration options. 