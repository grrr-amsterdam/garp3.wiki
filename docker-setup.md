# Docker Setup

## Grab Docker Desktop
Docker Desktop contains all tools you need to run Docker and Docker Compose: [Download](https://www.docker.com/products/docker-desktop) and install it.

## Start the Docker client
Make sure the happy little whale is running in your task bar.

## Optional: the `dock` shortcut to run Docker commands
Install the shortcut below in your shell to shorten the syntax to run commands on your running `web` container.
Now, instead of:
```bash
$ docker-compose exec web [command]
```
You can run:
```bash
$ dock [command]
```
For instance:
```bash
$ dock ls
$ dock bash
$ dock g spawn
$ dock g snippet create
```

### Bash
For in your `~/.bash_profile`:
```bash
function dock {
    docker-compose exec web "$@"
}
```
### Fish shell
Add this function with `funced dock` and then save with `funcsave dock`.
```bash
function dock
    docker-compose exec web $argv
end
```

### ZSH
Activate the `docker-compose` bundle. And use the alias `dce web ...`