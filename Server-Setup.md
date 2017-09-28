This page describes how to set up the server for development on your machine.

## Prerequisites and Dependencies

The server is tested on Ubuntu 16.04. It will probably work on most Linux distros, but we make no guarantees. For a bare-bones setup (you can get the server running, but most functions won't be usable), you will need to install:

- `nodejs` 6.11+
- `npm` 3.10+
- `git`

To have a fully-featured setup, you will want to have:

- `mongodb` 3.4+
- `postgresql` 9.5+
- `python` 3.5+

All of the dependencies can be installed automatically with the `install_deps.sh` script (of course, you will need `git` installed to clone the repo and get that script). See the installation instructions below.

## Installation

**Note:** This will kill anything running on port 80 or 443. Before running these commands, make sure you don't have any other important webservers running or they will be killed.

When you are setting up the server for the first time, `cd` into the directory you want the server to be based in and run:
```
git clone https://github.com/sharesci/sharesci.git ./sharesci
cd sharesci
git checkout devel
sudo ./scripts/install_deps.sh
sudo ./scripts/set_up_database.sh
```

This will set up the environment for the server. Then you can run the server with:

```
sudo ./scripts/start_server.sh
```

You should see a message indicating the HTTP server is started and running on port 80, and if you open up `localhost` in a web browser you should find the site running there. You may also see an error about missing certificates for HTTPS, which is normal. The default setup will look for SSL certificates based on their location on the production server, which is almost certainly different than your machine.

If you get an error about port 80 being inaccessible (EACCES error), double-check that you ran the final command with `sudo` correctly. If you cannot use `sudo`, go into the `server.js` file in the root of the repository and change the port number `80` of `http.createServer(app).listen(80)` to a port number higher than `1024`. You will also want to change the port number of `https.createServer(https_options, app).listen(443)` to be larger than `1024` if you want to use HTTPS.

If you get a PostgreSQL error while using the site about the database not existing, double-check that you ran the `set_up_database.sh` script, and make sure both MongoDB and PostgreSQL are running with `sudo systemctl status mongod` and `sudo systemctl status postgresql`.


## Configuration

There are a couple settings you might want to change to make the server easier to use when developing on your system. First, take a look at `sharesci/util/tls-options.js`, which lets you provide the location of TLS/SSL certificates on your system to enable HTTPS.

Also look in `sharesci/server.js`, which starts up the server. It has the port numbers that the server tries to run on, so you can tweak those if you want to test on a nonstandard port.

The `sharesci/util/sharesci-pg-db.js` file contains connection info for the PostgreSQL database, which you can change if you want to change the DB name, DB user name, or DB user password. Unfortunately, changing MongoDB connection options is not so easy, as it is duplicated in all the files that use MongoDB. It would be good to refactor this to make the MongoDB settings as easy to change as the PostgreSQL ones.


## Next Steps

Now that you (hopefully) have the server up and running, you may want to try running some [tests](https://github.com/sharesci/sharesci/wiki/Testing) to make sure you did everything correctly, or read more about how the [backend](https://github.com/sharesci/sharesci/wiki/Backend-Architecture) and [frontend](https://github.com/sharesci/sharesci/wiki/Frontend-Architecture) code works.
