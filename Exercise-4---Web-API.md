# Exercise 4 Web API
## Overview 
In this exercise we will practice the `WebAPI` framework.

### Step 1 - Creating the application
* Create a new Asp.net application, use `Asp.net Web API` template as base
* Configure the application to run without a browser, and set visual studio to the profile with the name of your project (not IIS Express)

### Step 2 - Middlewares
* Create a new `Help` Middleware
* The middleware should only catch the url `/help`
* The middleware should return text explaining how to use the APIs that will be defined in the future steps. 
    - For now, just return "HELP"
    - Later, once you have defined other apis, come back to this text and write instructions on how to use the API

### Step 3 - WebAPI controller
* Create a new API Controller and call it `MoviesController`
* Create a static list of strings, and initialize it to contain the names of 5 of your favortie films
* The controller should handle all urls starting with `/api/movies`
* Create a method to handle `GET /api/movies` that returns all the movies
* Add an optional parameter, called `startWith` that will be read from the **Query**. If used, return only movies starting with the value of that parameter. (so calling `GET /api/movies?startWith=p` should return only movies starting with `p`)
* Add a method to handle `POST /api/movies` that adds a new movie to the list. The movie name should be read from the body
* Add a method to handle `GET /api/movies/2` so that it returns movie number 2  (zero based)
* Add a method to handle `DELETE /api/movies/2` so that it deletes movie number 2 (zero based)
* Add a method to handle `PUT /api/movies/2` so that it replaces movie number 2 with the name passed in the body

