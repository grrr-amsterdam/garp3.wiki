# Setup
First, make sure you followed our [Docker setup](docker-setup) instructions.

In case you run into problems, refer to the [Docker troubleshooting](docker-troubleshooting).

# Usage
[Starting up the containers](#starting-up-the-docker-containers)

[Preparing the project](#preparing-the-project)

[Running commands](#running-commands-on-the-container)

[Logging in](#logging-into-the-container)

[Stopping](#stopping-the-docker-environment)

## Starting up the Docker containers
* `cd` into to the project directory.
* Run `docker-compose up`
This will pull images, build containers and fire up the Docker Compose cluster, returning the log output of all containers (both database and web server) directly into your terminal.

## Accessing containers

To access a container you have to add a port mapping to the service in the Docker Compose configuration. A common port mapping is `10000:80`. This will map port 80 in the container to port 10000 on the host. The application is available on [localhost:10000](http://localhost:10000).

## Execute commands in a container

There are two ways to run a command in a container. `exec` or `run`. The first executes the command inside a running container. The second spins up a new container, executes the command and stops the container. Mostly you have to use `exec`.

## Preparing the project
### Database
First off, you need a functional database. You can either start off with an empty database, or use a dump from the (production) database server.
Then, make sure your Docker container is running.

#### Database without content
[Run the commands](#Execute commands in a container) below in the container that runs Garp. Usually `web` or `app`. 

* Run `g spawn` to setup the database scheme and the MySQL views.
* Run `g snippet create` to create essential text snippets (often necessary, not always).
* Run `g spawn --e=testing` and `dock g snippet create --e=testing` to prepare the unit testing database.

#### Database with content
* Place an `.sql` database dump (f.i. from the production database) in the root of your project directory.
* Connect to the web server, then run the `mysql` client to import your database dump into the database server.
```bash
$ dock bash
$ mysql -h db --password=secret -u root my_database < my_database_dump.sql
```
Note that:
* The file `my_database_dump.sql` doesn't need a full path, because we are inside the web server, in `/var/www/html`, where your local project directory is mounted to.
* The web server (addressed by using `dock`) can reach the database server by hostname `db`, as defined in `docker-compose.yml`. The password for the root database user is also defined in that file.

### Frontend assets
* If there is CSS or Javascript missing, you will need to build it:
```bash
$ dock npm i
$ dock gulp
```

## Running commands on the container
There are two ways of running commands in a Docker context.

### On a running container
```bash
$ dock [command]
```
Which is short for:
```bash
$ docker exec -it [project]_web_1 [command]
```
This is the most efficient way, it will execute on the running container.

### On a new container
You can also spin up a new 'web' container for a one-off command:
```bash
$ docker-compose run web [command]
```
This takes up its own resources (thus slower and less efficient) and you can not control the running instance in this way. But it provides an isolated environment and easy syntax.

### Examples
Get directory listing within the container:
```bash
$ dock ls
```

Install NPM packages with the npm version installed in the container:
```bash
$ dock npm i
```

Run a Garp 'Spawn' command, generating models:
```bash
$ dock g spawn
```

### Logging into the container
With the same `exec` command, we can also open a shell session to our web server container:
```bash
$ dock bash
```
or if you want Fish shell:
```bash
$ dock fish
```
Or connect to the database container instead:
```bash
$ docker exec -it [project]_db_1 bash
```
The names `web` and `db` correspond with container names configured in `docker-compose.yml`, `web_1` is incorporated in the `dock` shortcut.

## Stopping the Docker environment
Stop the cluster:
```bash
$ docker-compose stop
```
If this somehow doesn't work, see our chapter on [Docker troubleshooting](docker-troubleshooting#everything-snafu).