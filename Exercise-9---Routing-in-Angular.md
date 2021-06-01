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
* Run the json server on the jokes.json file. This will serve 387 jokes on port 3000 for your viewing pleasure :-)

## Step 2 - Application routing skeleton
* Create a new app and call it **Day 18/jokes-routing**
* Make sure to create it **WITH ROUTING**
* Add 2 empty (for now) components
    - search-page
    - joke-page
* Configure the router to support 2 paths
    - search - will present the search page
    - joke/:keyword/:index - will present a specific joke according to the keyword searched and the index of the joke in the results list
* Configure the router to redirect the empty path to the search page
* Place a `router-outlet` in the root component
* Make sure you autmatically enter the search page

## Step 3 - Service
* Create a `Joke` type that represents the structure of each joke. You can use 
* Create a service that will use Http to query the server running in port 3000
    - Implement a method: `getJoke(keyword: string, index: number): Promise<Joke>` to return a single joke
    - Note you can use the http query params: q, _start and _limit to make `json-server` return a single joke from a specfici full text search by index
    - For more information on json-server options, refer to the [manual](https://www.npmjs.com/package/json-server#getting-started)

## Step 4 - The Search page
* Implement the search page so that the user enters a keyword
* When the user clicks "Search" button, route to /joke/[the keyword]/0 - which is the address of the first joke in the list of results of that specific keyword

## Step 5 - The Joke page
* Use the parameters from the route, and the service you wrote, to create an observable of joke
* Present the joke in the UI
    - Make sure to present the setup as a bold title and the punchline under it
    - Also show on the screen the "type" of joke
* Add a "Next" and "Prev" buttons that move to the next joke in the same result by increasing the index
* Add a "New Search" button that takes you to the "search" page to start a new search

## Special Challange 1 - Types
* Add a method to the service that returns a distinct list of types (knock-knock, programming, general...)
* In the search page, allow the user to select a single type of jokes and search only from there
* Of course, you need to also add it to the URL...

## Special Challange 2 - Hidden Punchline
* Each joke has a setup and a punchline - try to show only the setup, initially, with a button that the user clicks on to show the punchline
* Note - that since we are using reactive - it's not as simple as it may look because you need to reset the punchline to hidden everytime the user moves to the next joke...
* Still - with a few reactive tricks, you can solve it. Its even a little similar to an example we did in class :-)

ENJOY!


