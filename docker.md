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
* Start the cluster with one of the methods below
* Now you can run the site on [localhost](http://localhost), or a custom hostname you have defined in `/etc/hosts`, pointing to `127.0.0.1`.


### With log output
```bash
$ docker-sync-stack start
```
This will start `docker-sync` and then spin up the virtual instances, returning the log output of all containers (both database and web server) directly into your terminal.

### Daemon / background mode
```bash
$ docker-sync start
$ docker-compose up -d
```
This will run the Docker cluster in daemon mode, if you want your command prompt back and don't need full debug info in your terminal.


## Preparing the project
### Database
First off, you need a functional database. You can either start off with an empty database, or use a dump from the (production) database server.

#### Database without content
* Make sure your Docker container is running (with `docker-compose up -d`).
* Run `docker exec -it [project]_web_1 g spawn` to setup the database scheme and the MySQL views.
* Run `docker exec -it [project]_web_1 g snippet create` to create essential text snippets (often necessary, not always).

#### Database with content
* Make sure your Docker container is running (with `docker-compose up -d`).
* Place an `.sql` database dump (f.i. from the production database) in the root of your project directory.
* Connect to the web server, then run the `mysql` client to import your database dump into the database server.
```
$ docker exec -it [project]_web_1 bash
$ mysql -h db --password=secret -u root my_database < my_database_dump.sql
```
Note that:
* The file `my_database_dump.sql` doesn't need a full path, because we are inside the web server, in `/var/www/html`, where your local project directory is mounted to.
* The web server (addressed by using `dock`) can reach the database server by hostname `db`, as defined in `docker-compose.yml`. The password for the root database user is also defined in that file.

### Frontend assets
* If there is CSS or Javascript missing, you will need to build it:
```
$ docker exec -it [project]_web_1 npm i
$ docker exec -it [project]_web_1 gulp
```

## Running commands on the container
There are two ways of running commands in a Docker context.

### On a running container
```
$ docker exec -it [project]_web_1 [command]
```
For instance:
```
$ docker exec -it example_web_1 bash
$ docker exec -it example_web_1 g spawn
```
This is the most efficient way, it will execute on the running container.

### On a new container
You can also spin up a new 'web' container for a one-off command:
```
$ docker-compose run web [command]
```
For instance:
```
$ docker-compose run web bash
$ docker-compose run web bash
```
This takes up its own resources (thus slower and less efficient) and you can not control the running instance in this way. But it provides an isolated environment and easy syntax.

### Examples
Get directory listing within the container:
```
$ docker exec -it [project]_web_1 ls
```

Install NPM packages with the npm version installed in the container:
```
$ docker exec -it [project]_web_1 npm i
```

Run a Garp 'Spawn' command, generating models:
```
$ docker exec -it [project]_web_1 g spawn
```

### Logging into the container
With the same `exec` command, we can also open a shell session to our web server container:
```
$ docker exec -it [project]_web_1 bash
```
or if you want Fish shell:
```
$ docker exec -it [project]_web_1 fish
```
Or connect to the database container instead:
```
$ docker exec -it [project]_db_1 bash
```
(The names `web` and `db` correspond with container names configured in `docker-compose.yml`.

## Stopping the Docker environment
* Use `docker-compose stop`, or
* Use `docker-compose down` if you want to recreate your containers.
Your database data will persist, since it's stored in it's own container.