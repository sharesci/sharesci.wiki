# Backend Architecture

## Directory Structure
The backend code is split into two parts: The routes and the controllers.
Routes live under `sharesci/routes`, and are responsible for calling the
appropriate controller based on the URL the user requested. The controllers,
which live in the `sharesci/controllers` directory, have the code for actually
implementing the site's features. The easiest way to understand how all this is
put together is probably to just take a look inside `sharesci/server.js` and
trace through what happens when the user requests a particular URL. For completeness, though, here is a basic example:

Suppose the user requested `/api/v1/users/johnsmith`, where `johnsmith` is
a username. The routing code in `sharesci/server.js` would call the router at
`sharesci/routes/index.js`, which would call the sub-router at
`sharesci/routes/api/index.js`, and so on until the request reached the router
at `sharesci/routes/api/v1/users/index.js`. This router knows how to handle the
requested URL, so it would parse out the final `johnsmith` and pass it as an
argument to the appropriate controller. In this case, the request is supposed
to get the user's information, so the router would call the `getUserInfo()`
function in `sharesci/controllers/api/v1/users/index.js`.

The main advantage of this structure is that it separates routing from the
actual backend functionality, so if the same functionality should be accessible
from two different URLs (especially relevant if we make a v2 API where a few
endpoints have no change from the v1 code) or if a resource needs to be moved
to a new location, this can be implemented relatively easily. The layout of the
`routes` directory can also mimic the URL structure so it is easy to find the
code related to a particular feature. The layout was initially inspired by
a [blog
post](https://www.caffeinecoding.com/better-express-routing-for-nodejs/) that
gives a more detailed description.


## REST API

The REST API endpoints are documented using [Swagger](https://swagger.io/), in
the `sharesci/doc/swagger/swagger.json` file. To view or edit the documention,
the best way is with the [Swagger Editor](http://editor.swagger.io/), where you
can just upload the `swagger.json` file and start editing with a live preview.
Converting to YAML for editing may be easier, but it's up to personal
preference. Just remember to convert back to JSON when you're done.


