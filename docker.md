# Getting started

If you're not familiar with Docker read [the getting started on docker.com](https://docs.docker.com/get-started/). Get yourself familiar with images, containers and services. Also read about volumes and port mappings. Then you're ready to start!

# Setup
First, make sure you followed our [Docker setup](docker-setup) instructions.

In case you run into problems, refer to the [Docker troubleshooting](docker-troubleshooting).

# Usage
[Starting up the containers](#starting-up-the-docker-containers)

[Accessing services](#accessing-services)

[Preparing the project](#preparing-the-project)

[Change your stack](#change-your-stack)

[Running commands](#running-commands-on-the-container)

[Logging in](#logging-into-the-container)

[Stopping](#stopping-the-docker-environment)

## Starting up the Docker containers
* `cd` into to the project directory.
* Run `docker-compose up`
This will pull images, build containers and fire up the Docker Compose cluster, returning the log output of all containers (both database and web server) directly into your terminal.

Use `docker-compose start` when the `docker-compose.yml` hasn't changed and you can reuse the created containers from `up`. It's a little bit faster to start all services.

## Accessing services

To access a container you have to add a port mapping to the service in the Docker Compose configuration. A common port mapping is `10000:80`. This will map port 80 in the container to port 10000 on the host. The application is available on [localhost:10000](http://localhost:10000).

## Preparing the project
### Database
First off, you need a functional database. You can either start off with an empty database, or use a dump from the (production) database server.
Then, make sure your Docker container is running.

#### Database without content
[Run the commands](#running-commands-on-the-container) below in the container that runs Garp. Usually `web` or `app`. 

* Run `g spawn` to setup the database scheme and the MySQL views.
* Run `g snippet create` to create essential text snippets (often necessary, not always).
* Run `g spawn --e=testing` and `g snippet create --e=testing` to prepare the unit testing database.

#### Database with content
* Place an `.sql` database dump (f.i. from the production database) in the root of your project directory.
* Connect to the web server, then run the `mysql` client to import your database dump into the database server.
```bash
$ docker-compose exec [service] bash
$ mysql -h [db-service] --password=secret -u root my_database
$ source my_database_dump.sql
```
Note that:
* The file `my_database_dump.sql` doesn't need a full path, because we are inside the web server, in `/var/www/html`, where your local project directory is mounted to.
* The web server can reach the database server by the service name, because it equal to the host name. Services names are defined in `docker-compose.yml`. The password for the root database user is also defined in that file.

### Frontend assets
* If there is CSS or Javascript missing, you will need to build it:
```bash
$ docker-compose exec [service] npm i
$ docker-compose exec [service] gulp
```

## Change your stack

There're occasion when you want to change the stack. Add port mapping, [using NFS on MacOS](Docker-NFS), changing env vars or adding volumes are all changes you can do in `docker-compose.override.yml`. Don't commit that file. It's automatically merged with `docker-compose.yml`. Read more about [using multiple Compose configurations](https://docs.docker.com/compose/extends/).

## Running commands on the container
There are two ways of running commands in a Docker context.

### On a running container
```bash
docker-compose exec [service] [command]
```

### On a new container
You can also spin up a new 'web' container for a one-off command:
```bash
$ docker-compose run web [command]
```
This takes up its own resources (thus slower and less efficient) and you can not control the running instance in this way. But it provides an isolated environment and easy syntax.

Using run is mandatory when a container doesn't have a demonised process. Web and database servers are demonised processes so `exec` is preferred.

### Examples
Get directory listing within the container:
```bash
$ docker-compose exec [service] ls
```

Install NPM packages with the npm version installed in the container:
```bash
$ docker-compose exec [service] npm i
```

Run a Garp 'Spawn' command, generating models:
```bash
$ docker-compose exec [service] g spawn
```

### Logging into the container

With the same `exec` command, we can also open a shell session to our web server container:
```bash
$ docker-compose exec [service] bash
```

## Stopping the Docker environment
Stop the cluster:
```bash
$ docker-compose stop
```
If this somehow doesn't work, see our chapter on [Docker troubleshooting](docker-troubleshooting#everything-snafu).