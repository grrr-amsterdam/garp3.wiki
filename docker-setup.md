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

### Bundler
* Include it in your `Gemfile`: `gem 'docker-sync', '~> 0.4.6'`
* Use `bundle install` to install your Ruby dependencies.

### One-off
```bash
$ gem install docker-sync
```