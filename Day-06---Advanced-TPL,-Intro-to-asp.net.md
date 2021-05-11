## Day 06 - Advanced TPL, Intro to ASP.net
### Projects:
|     |     |
| --- | --- |
| [Fun With TPL](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2006/FunWithTpl) | Remains of the project we have started yesterday |
| [Exploring Async](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2006/ExplringAsync) | Exploring the behavior of async-await | 
| [Json Server Sample](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2006/json-server-sample) | Introduction to Restful API using Json Server |
| [Our First Web API](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2006/OurFirstWebApi) | Quick tutorial of web api project in ASP.net |

### Async Await
* We have explored how async await works
* We noticed that in the **TPL Paradigm**, each method is considered **0 time** method.
* When we declare a method as `async`, we define a **0 time** method that has a second part that runs **"Later"**
* We saw that `ContinueWith` actually returns a Task which represents the chaining of the original task and the continuation delegate
* We saw that `async` methods also return such a `Task`

### Task creators
We saw that we have 8 different ways to create a task
|   |        |       |
| - | ------ | ----- |
| 1 | `Task.FromResult<T>` | Creates a completed `Task<T>` with the provided result |
| 2 | `Task.FromException<T>` | Creates a faulted `Task<T>` with the provided exception |
| 3 | `Task.Delay` | Creates a `Task` in progress, that will automatically complete after the provided time has passed |
| 4 | `Task.Factory.StartNew<T>` | sends code to run in the thread pull and returns a task to monitor the status of execution and result |
| 5 | `task.ContinueWith<T>` | Chains a delegate to the source task and returns a new Task representing the combined result |
| 6 | `Task.WhenAll` | Takes a colleciton of tasks and returns a single tasks the completes when **all** tasks are completed and has the results of all of them as an array of results |
| 7 | `Task.WhenAny` | Takes a colleciton of tasks and returns a single tasks the completes when **any** tasks are completed and has the first task that completed as result |
| 8 | `TaskCompletionSource` | A helper class that allows us to create a Task which we control when it ends and with what result |

### Introduction to HTTP, Restful services and Single page apps
* We talked about the evolution of the web and how it has started as a huge document collection
* We talked about how "smart servers" evolved, so that they generate the html documents **per demand**
* We saw how the "smart server" paradigm evolved to use templates instead of scripts that output HTML
* We talked about **AJAX** and what it represents
* We saw how Single page applications were the next natural step and how it is today the most common paradigm
* We talked about the protocols: `IP`, `TCP`, `UDP`, `FTP`, `HTTP` and how they behave
* We talked about the `HTTP` protocol that is based on single request and single response. 
* We saw the structure of a `HTTP Request` and `Http Response` and understood the parts:
    - Header: Contains a key-value colleciton of metadata
    - Body: Contains the main request\response data
    - Verb: (Request only), the action that the request asks. can be: 
        * GET: to query data (has no body)
        * POST: to create new data (data is provided in the body)
        * PUT: to replace an existing entity (data is provided in whole in the body)
        * DELETE: to delete an existing entity
        * PATCH: to modify specific properties of an entity (while `PUT` replaces the entire entity)
        * OPTIONS: to query the communication options, usually called automatically by the browser
    - URL: (Request only), the entity or entities that the request concerns, possibly with query parameters
    - Status Code: (Response only), a 3 digit number representing the response status. 
        * **1?? Category: Informational**
        * **2?? Category: Success**
        * 200: OK 
        * 201: Created (enhancement of 200, for POST operations that indicate that new data was created. Usually we send a location header with the url of the new entity)
        * **3?? Category: Redirect**
        * 301: Moved (the entity exists but it was moved to a new URL. The browsers will usually automatically resend a new request with the new location)
        * **4?? Category: User Error**
        * 400: Bad Request (The user request has an error)
        * 401: Unauthorized (Authentication of user failed, bad username or password)
        * 403: Forbidden (The user is not allowed to get the entity)
        * 404: Not found (the entity does not exist)
        * **5?? Category: Internal Error**

### JSON Server and our first Web API app
* We have seen how to download a tool called **json-server** (written in javascript) which is a quick tiny tool that serves a json file as restful service and allows to modify the json file through it
* We used it to run an example of `localhost:3000` and practice how to run restfull requests
* We installed a tool called **Postman** that helps us to edit and send HTTP requests
* We created a new .net project of type `ASP.net` application
* We understood that asp.net is a layer on top of .net, that helps us with web applications
* We enumerated the technlogies that rely on asp.net and add specific abilities: 
    - **Web Forms and Web Pages**: `aspx` files
    - **MVC.net**: cshtml files, Razor engine and supporting the Model-View-Controller pattern
    - **Web API**: Restful API implementation on .net
* We created our first sample WEB API project
      