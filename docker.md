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
* Run `docker-sync-stack start`
This will start `docker-sync` and fire up the Docker Compose cluster, returning the log output of all containers (both database and web server) directly into your terminal.
* Now you can run the site on [localhost](http://localhost), or a custom hostname you have defined in `/etc/hosts`, pointing to `127.0.0.1`.


## Preparing the project
The commands below assume you have the `dock` shortcut in place, as described in the [Docker setup](docker-setup) instructions. If you don't have that, use `docker exec -it [project]_web_1 [command]` instead of `dock [command]`.

### Database
First off, you need a functional database. You can either start off with an empty database, or use a dump from the (production) database server.
Then, make sure your Docker container is running (with `docker-sync-stack start`).

#### Database without content
* Run `dock g spawn` to setup the database scheme and the MySQL views.
* Run `dock g snippet create` to create essential text snippets (often necessary, not always).

#### Database with content
* Place an `.sql` database dump (f.i. from the production database) in the root of your project directory.
* Connect to the web server, then run the `mysql` client to import your database dump into the database server.
```
$ dock bash
$ mysql -h db --password=secret -u root my_database < my_database_dump.sql
```
Note that:
* The file `my_database_dump.sql` doesn't need a full path, because we are inside the web server, in `/var/www/html`, where your local project directory is mounted to.
* The web server (addressed by using `dock`) can reach the database server by hostname `db`, as defined in `docker-compose.yml`. The password for the root database user is also defined in that file.

### Frontend assets
* If there is CSS or Javascript missing, you will need to build it:
```
$ dock npm i
$ dock gulp
```

## Running commands on the container
There are two ways of running commands in a Docker context.

### On a running container
```
$ dock [command]
```
Which is short for:
```
$ docker exec -it [project]_web_1 [command]
```
For instance:
```
$ dock bash
$ dock g spawn
$ dock g test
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
$ docker-compose run web g spawn
```
This takes up its own resources (thus slower and less efficient) and you can not control the running instance in this way. But it provides an isolated environment and easy syntax.

### Examples
Get directory listing within the container:
```
$ dock ls
```

Install NPM packages with the npm version installed in the container:
```
$ dock npm i
```

Run a Garp 'Spawn' command, generating models:
```
$ dock g spawn
```

### Logging into the container
With the same `exec` command, we can also open a shell session to our web server container:
```
$ dock bash
```
or if you want Fish shell:
```
$ dock fish
```
Or connect to the database container instead:
```
$ docker exec -it [project]_db_1 bash
```
The names `web` and `db` correspond with container names configured in `docker-compose.yml`, `web_1` is incorporated in the `dock` shortcut.

## Stopping the Docker environment
* Use `docker-compose stop`, or
* Use `docker-compose down` if you want to recreate your containers.
Your database data will persist, since it's stored in it's own container.
* Use `docker-sync-stack clean` to manually clean the file sync stack.