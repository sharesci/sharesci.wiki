This page describes how to set up the server for development on your machine.

## Prerequisites and Dependencies

The server is tested on Ubuntu 16.04. It will probably work on most Linux distros, but we make no guarantees. For a bare-bones setup (you can get the server running, but most functions won't be usable), you will need to install:

- `nodejs` 6.11+
- `npm` 3.10+
- `git`

To have a fully-featured setup, you will want to have:

- `mongodb` 3.4+
- `postgresql` 9.6+
- `python` 3.5+

## Installation

**Note:** This will kill anything running on port 80 or 443. Before running these commands, make sure you don't have any other important webservers running or they will be killed.

Just `cd` into the directory you want the server to be based in and run:
```
git clone https://github.com/sharesci/sharesci.git ./worktree
cd worktree
sudo ./scripts/start_server.sh
```

You should see a message indicating the HTTP server is started and running on port 80. You may also see an error about missing certificates for HTTPS, which is normal. The default setup will look for SSL certificates based on their location on the production server, which is almost certainly different than your machine.

If you get an error about port 80 being inaccessible (EACCES error), double-check that you ran the final command with `sudo` correctly. If you cannot use `sudo`, go into the `server.js` file in the root of the repository and change the port number `80` of `http.createServer(app).listen(80)` to a port number higher than `1024`. You will also want to change the port number of `https.createServer(https_options, app).listen(443)` to be larger than `1024` if you want to use HTTPS.