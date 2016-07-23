# Troubleshooting
## Port in use? Free the ports!
Make sure Apache / Nginx is not running on your local machine on port `80`.
The same goes for MySQL if it's running on port `3306` on `localhost`.
To stop those on a default OSX install:
```
$ sudo apachectl stop
$ mysql.server stop
```

## Old version of the Docker image
To enforce a pull of the latest used Docker images:
```
$ docker-compose pull
```

## `npm install` is choking!
If you have done an `npm install` before on your host system (f.i. OSX), these are not compiled for the right system inside the web server (Debian). 

Solution is to compile again inside the container:
* `rm -rf node_modules`
* `dock npm i`

## Can't reach host
* Is Docker running?
* Are you using the right IP address? In the beta client this is `localhost` by default, in the older client this is `192.168.99.100`.

## Everything SNAFU
If a machine is stuck and won't shut down, this usually works as a hardcore fallback method.
* Restart the Docker app
* `docker-compose down -v`
* `docker-compose up -d`