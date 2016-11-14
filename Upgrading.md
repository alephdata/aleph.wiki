If you have aleph installed via docker-compose, you can easily install new versions of Aleph by updating the repository. The following might be a sequence of commands for an upgrade:

```bash
$ cd $ALEPH_CODE_DIRECTORY
# For your deployment, you may have modified the docker-compose.yml and Dockerfile files which specify the deployment path. if you have such copies, make a backup before proceeding:
$ cp docker-compose.yml docker-compose.old.yml
# Next, discard any changes that may have been made to the local install:
$ git reset --hard HEAD
# Update from git:
$ git pull
# Clean up docker:
$ docker-compose stop
$ docker-compose kill
$ docker-compose rm -f
# Build the new docker images:
$ docker-compose build
# Upgrade the database:
$ docker-compose run worker aleph upgrade
# And, that should be it! 
```
