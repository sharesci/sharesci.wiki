
The front-end of the website has been developed using typescript language and Angular 2 framework. The front-end code lives under `sharesci/client` directory.

## Build
Run `ng build` under `sharesci/client` directory to build the angular project. The build artifacts will be stored in the `sharesci/client/dist/` directory. Use the `-prod` flag for a production build.

## Directory Structure
We are following the recommended angular 2 style guide to structure the client-side code. We are also following the standard naming conventions specified in the angular 2 style guide to name all the client-side files. Due to the small size of our application, all the components of angular application are currently under one root module. As our application grows we will refactor our code and separate each feature in a different angular module.

## Components
Our application is a single page application. All the views are part of a single HTML page, and the view is dynamically updated as user interacts with the application. The application has total of seven views and each view is controlled by a separate angular component and styled by a separate stylesheet. All the components are listed below.
1. Home      2. Login     3. Account     4. Search-Results     5. Article     6. Upload     7.Create-Account
Besides the seven main component listed above, we also have a navbar component which is used by all the main components.

## Services
The client communicates with the server through angular services. All the components consume these services to send and receive data from server. Currently, client has total of four services that communicates with server. The Authentication Service is used to login and logout user. The article service is used to get the metadata and the pdf of article by posting the artcle_id to the article API. The search_result service is used to get the list of articles from server based on the user search query. The account service is used to get the user account information such as name, username, institution etc. and to modify this information. Besides these four main services, we also developed an internal service to share data between components. This internal service does not communicate with server and is solely used to exchange data between different components.

## Entities
The server API sends the data to client in a specific format. The structure of all the server-side entities is also defined on client side using typescript interfaces. Having a common definition of entities on both server side and client side makes it easier to transform a json object sent by server into a typescript interface, and also reduces the possibility of error. The client has currently three entities defined: Article, User and Search-Results.


