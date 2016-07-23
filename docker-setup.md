# Docker Setup

## Score the Docker client
You will need the client which uses native containerization, as opposed to a VirtualBox layer.
This is always the case on Linux, but on Mac and Windows you need the Beta client (at least, in July 2016).
https://beta.docker.com

## Start the Docker client
Make sure the happy little whale is running in your task bar.

## Shortcut on your host
To make it easy to directly run commands on the container, we will create a shortcut on our host.

### For Bash
Create a function in f.i. your `~/.bash_profile`:
```
function dock {
    docker exec -it ${PWD##*/}_web_1 $argv
}
```
And then source your script:
```
. ~/.bash_profile
```

### For Fish shell
Create a fish function:
```
function dock
    docker exec -it (basename $PWD)_web_1 $argv
end
funcsave dock
```