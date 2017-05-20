# Docker Setup

## Grab the Docker client
You will need the client which uses native containerization, as opposed to a VirtualBox layer.
This is always the case on Linux, but on Mac and Windows you need the Beta client (at least, in July 2016).
https://beta.docker.com

## Start the Docker client
Make sure the happy little whale is running in your task bar.

## Docker-sync
To improve performance during development with Docker, we use the `docker-sync` Ruby gem.
Be sure to have it installed with one of these methods:

### Method 1: One-off
```bash
$ gem install docker-sync
```

### Method 2: Bundler
Include it in your `Gemfile`:
```
gem 'docker-sync', '~> 0.4.6'
```
Install Bundler if you don't have it yet:
```bash
$ gem install bundler
```
Then use Bundler to install your Ruby dependencies:
```bash
$ bundle install
```

## Optional: the `dock` shortcut to run Docker commands
Install the shortcut below in your shell to shorten the syntax to run commands on your running `web` container.
Now, instead of:
```bash
$ docker exec -it myproject_web_1 [command]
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
    docker exec -it ${PWD##*/}_web_1 "$@"
}
```
### Fish shell
Add this function with `funced dock` and then save with `funcsave dock`.
```bash
function dock
    docker exec -it (basename $PWD)_web_1 $argv
end
```