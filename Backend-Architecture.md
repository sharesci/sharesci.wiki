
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


## Main Features

### Article Storage

The metadata for all the articles on the site are stored in MongoDB (DB name `sharesci`). Not all articles have a full-text PDF available, but those that do will have a "file" property with the name of the file on disk that the PDF resides in. All the files are stored in the `sharesci/uploads` directory. The REST API itself for article management is relatively simple: Retrieving an article simply fetches the requested info from MongoDB, and possibly gets the file from the upload folder as well. Adding an article adds metadata to MongoDB and possibly puts a new file in the upload folder.

When an article is uploaded multiple times, old copies are not deleted. Instead, each new upload creates a new "version" in the database. This is inspired by arXiv, which uses a versioning system as well so that anything uploaded is preserved forever.

Initially, we populate the database with articles from arXiv and (possibly in the future) other data sources. More information on this can be found on the [ArXiv Harvesting page](ArXiv-Harvesting).


### User Accounts and Authentication

User account information is managed in PostgreSQL. It is a simple account system at the moment, with just a few fields like username, email, first name, last name, etc. Passwords are stored securely via salting and hashing. The REST endpoints corresponding to users are as one would expect: There is login, logout, create account, change password, etc.

A main point of note is that the login system uses session-based authentication. This isn't the best design for a REST API, so alternatives are probably worth investigating. There is also an option to log in with ORCID, but it basically serves as a password replacement right now and still uses the sessions under the hood.

### Article Search

Currently searches for articles use MongoDB's built-in search capabilities. This works reasonably well, but has some disadvantages:
- it can be quite slow (several seconds per query)
- Mongo only allows one text index per collection, so all the text fields are lumped into one index, making granular searches difficult
- Mongo's search is a general text search, and not optimized specifically for searching research papers

For these reasons, we have begun developing a custom search engine to better meet our needs, and also go beyond mere search to enable document clustering and personalized recommendations. It is not yet integrated into the site, but the files can be found in the `sharesci/script` folder. There are also articles on this wiki describing the basic [search algorithm](Search-Algorithm), some [improvements](Query-Parameter-Optimization) we've made, and the [reduced dataset](Cranfield-Notes) we're testing on before we start indexing full arXiv papers.
