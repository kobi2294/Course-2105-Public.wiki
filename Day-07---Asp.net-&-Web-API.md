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

### Middlewares

### Introduction to WebAPI
