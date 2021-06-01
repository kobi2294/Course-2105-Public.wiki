# Exercise 9 - Routing in Angular
## Exercise name: **Day 18/jokes-routing**
## Goals
* Practice using `json-server` to create quick easy to use mock restful server
* Practice using the `HttpClientModule` to communicate with restful servers
* Practice creating entity models in angular and using them for type safety with downloaded data
* Practice using the angular router
* Practice reading parameters from the current route
* Practice using the router **reactively**

## Overview
In this exercise we will write a jokes search engine. The user can browse through a list of punchline jokes. To do that the user has to search for a keyword and then page through a list of results.

## Step 1 - Server
* Create a `server` folder
* Download the [following file](https://github.com/kobi2294/Course-2105-Public/blob/main/Resources/Ex9/jokes.json) into the server folder
* Install `json-server` from `npm` in case you have not already (make sure to install globally)
* Run the json server on the jokes.json file. This will serve 387 jokes for your viewing pleasure :-)

