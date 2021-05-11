## Day 07 - ASP.net and Web API
### Projects:
|     |     |
| --- | --- |
| [Fun With Async Delegates](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2007/FunWithAsyncDelegate) | An extension to TPL, showing how to create anonymous async delegates  | 
| [Fun With Middleware](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2007/FunWithMiddleware) | Fun with asp.net middleware  | 
| [Fun With Web API](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2007/FunWithWebApi) | An introduction to WebAPI  | 
| [Exercise 4 solution](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2007/Exercise4Solution) | Solution to exercise 4 | 

### TPL Async Delegates
* We have seen how to create async Lambda expressions
* We discussed the fact the adding `async` to a method does not change it's delegate type
* We saw that we can mark a lmbda expression as async by adding the keyword `async` before the parameters. for example: `async () => await Task.Delay(2000)`
* We saw that we can send async delegates as value to parameter of type `Action`
* We also saw that you can send async delegates as value to parameter of type `Func<Task>`

### Introduction to Asp.net
* We talked about ASP.net and saw that it is implemented using a **Pipeline**
* We said that the pipeline consists of `Middleware`s, each middleware is allowed to get the request and affect the response
* We saw that each middleware can choose the either pass control to the next middleware or shortcut the pipeline
* We learned the ASP.net comes with a collection of prebuilt middlewares

### Middlewares
* We learned how to use `app.Run` to define the last middleware in the pipeline
* We learned that we can use `App.Use` to define a middlware that can optionally call the next middleware
* We learned that we can use `App.Map` to branch to an alternative pipeline
* We learned that we can build more `Best Practice Compatible` middlware by implementing a class that:
    - Takes a `RequestDelegate` in the constructor
    - Implements an `Invoke` method returning a `Task`
    - The `Invoke` method should take an `HttpContext` parameter to access the request and affect the response

### Introduction to WebAPI
* We talked a little about **Reflection attributes** as ways to decorate classes and properties with extra information that can be used by engines developed in .net
* We saw how to create Web API controllers and understood that they are classes that encapsulate several URL methods
* We saw how to create a web method and describe the route that points to that controller method
* We saw 3 binding techniques
    - URL binding: where we describe the URL template with placeholders in the method attribute and then add a parameter with the same name as the placeholder.
    - Body binding: where we add a `[FromBody]` attribute to one of the parameters, indicating that this value comes from the body of the request
    - Query binding: where the value of a parameter comes from the query part of the url. We use `[FromQuery]` attribute to indicate that.
* We implemented a few controller methods to support **CRUD** operations. 
    - GET method to query data (using optional query parameters)
    - POST method to add data
    - DELETE method to remove data
    - PUT method to replace data



