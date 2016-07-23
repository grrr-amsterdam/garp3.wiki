# Setup
First, make sure you followed our [Docker setup](docker-setup) instructions.

In case you run into problems, refer to the [Docker troubleshooting](docker-troubleshooting).

# Usage
## Starting up the Docker environment
* cd into to the project directory.
* Run `docker-compose up`, which will start up the virtual instances, returning the log output of all containers (both database and web server) directly in your screen.
* Or use `docker-compose up -d` instead, to run in daemon mode, if you want your command prompt back and don't need full debug info in your terminal.
* Now you can run the site on [localhost](http://localhost), or a custom hostname you have defined in `/etc/hosts`, pointing to `127.0.0.1`.

## Stopping the Docker environment
* Use `docker-compose stop`, or
* Use `docker-compose down -v` if you want to recreate your containers.
Your database data will persist, since it's stored in the local directory on the host.

## Running commands on the container
Make sure you have the `dock` shortcut in your shell, as described in the [Docker setup](docker-setup).
From then on, you can run commands within the container directly with `dock [COMMAND]`.

Get directory listing within the container:
`$ dock ls`

Install NPM packages with the npm version installed in the container:
```
$ dock npm i
```

Run a Garp 'Spawn' command, generating models:
```
$ dock g spawn
```

### Loggin into the container
With the same shortcut, we can also open a shell session to our container:
```
$ dock bash
```
or if you want Fish shell:
```
$ dock fish
```
