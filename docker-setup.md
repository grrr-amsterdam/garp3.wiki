# Docker Setup
Docker enables you to get going with a development environment that's ready to run out-of-the-box. It ensures we are all running the same (Linux based) environment and takes away the pain of installing dependencies.

## Score the Docker client
You will need the client which uses native containerization, as opposed to a VirtualBox layer.
This is always the case on Linux, but on Mac and Windows you need the Beta client (at least, in July 2016).
https://beta.docker.com

## Start the Docker client
Make sure the happy little whale is running in your task bar.

## Starting up the Docker environment
* cd into to the project directory.
* Run `docker-compose up`, which will start up the virtual instances, returning the log output of all containers (both database and web server) directly in your screen.
* Or use `docker-compose up -d` instead, to run in daemon mode, if you want your command prompt back and don't need full debug info in your terminal.
* Now you can run the site on [localhost](http://localhost), or a custom hostname you have defined in `/etc/hosts`, pointing to `127.0.0.1`.

## Stopping the Docker environment
* Use `docker-compose stop`, or
* Use `docker-compose down -v` if you want to recreate your containers.
Your database data will persist, since it's stored in the local directory on the host.

## Working with the Docker containers
### Shortcut on your host
To make it easy to directly run commands on the container, we will create a shortcut on our host.

For Bash, create a function in f.i. your `~/.bash_profile`:
```
function dock {
    docker exec -it ${PWD##*/}_web_1 $argv
}
```

For Fish shell, create a fish function:
```
function dock
    docker exec -it (basename $PWD)_web_1 $argv
end
```

### Running commands on the container
From then on, you can run commands directly with `dock [COMMAND]`.

Get directory listing within the container:
`$ dock ls`

Install NPM packages with the npm version installed in the container:
```
$ dock npm install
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

## Troubleshooting
### Port in use? Free the ports!
Make sure Apache / Nginx is not running on your local machine on port `80`.
The same goes for MySQL if it's running on port `3306` on `localhost`.
To stop those on a default OSX install:
```
$ sudo apachectl stop
$ mysql.server stop
```

### Old version of the Docker image
To enforce a pull of the latest used Docker images:
```
$ docker-compose pull
```