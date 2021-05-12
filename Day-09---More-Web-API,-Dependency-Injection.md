## Day 09 - More Web API, Dependency Injection
### Projects:
|     |     |
| --- | --- |
| [Courses App](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2009/CoursesApp) | Web API Project with improved best practices | 
| [Project 2 Solution](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2009/Project2Solution) | Solution to project 2 - cars and manufacturers | 

### Using `ActionResult<T>`
* We have seen how to use the inherited protected methods to return status code and perhaps some more metadata from the controllers
* We used `OK(result)` to return status 200 and result in the body
* We used `BadRequest()` to return status 400
* We used `NotFound()` to return 404
* We named single entity getter using the `Name` property on the `[HttpGet]` attribute
* We used `CreatedAtRoute(routeName, propertiesObject, result)` to return status 201 along with location header property

### Writing Services
* We have defined several groups of types
* We have seen that the new `record` type is best suited to create immutable entity types
* We have created serveral examples of service objects
* We have implemented the services using asyncronous methods
* We have seen how to extract interfaces of existing service

### Dependency Injection
* We have seen how to register types in the container using `AddSinglton`
* We saw how to define relations between an interface and the implementing class
* We saw how to consume dependencies in the controller constructor
* We saw how to consume dependencies also in the controller method using the `[FromServices]` attribute
* We saw how to consume dependencies in middleware constructor
* We saw how to consume dependencies in middleware `Invoke` methods as well and understood that the constructor is called only once in appliction startup while the invoke is called once per request
* We defined that `AddTransient` adds a dependency that is constructed once per resolution, so the instance is not shared
* We defined that `AddScoped` adds a dependenct that is constructed once per request, and is shared by all consumers of the same request
* We saw that we can not ask for scoped dependency in middleware constructor because it is not executed during the scope of a request
* We used dependency injection to share request specific data between various handlers of the same request
