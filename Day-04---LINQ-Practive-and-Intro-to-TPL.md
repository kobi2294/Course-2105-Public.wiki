## Day 04 - LINQ exercises, and Introduction to TPL
### Projects:
|     |     |
| --- | --- |
| [Exercise 3 solution](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2004/Exercise3) | A collection of small LINQ exercises  | 
| [Fun with TPL](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2004/FunWithTpl) | Introduction to TPL using WPF app |

### LINQ Recap
* We have summarized the LINQ operators we have seen yesterday
* We talked about **Deferred Operators**, **Semi Deferred** and **Eager** operators and how to find which operator is in which category

### Introduction to Asyncronous development
* We defined the concept of Thread as a means to run code in the CPU
* We defined the concept of Process 
* We understood that processes and threads are Operating system resources
* Processes can not touch each others memory, if they need to share data, they send the data through communication socket.
* Threads belong to processes, and are responsible to run code
* Each thread has its own stack, and other parts of memory, which makes it an expensive resource (in time) for the operatin system to allocate
* More so, the existance of many threads makes the CPU "time sharing" less effective. 
* We understood that classic concurrent programming used to synchronizing threads by blocking certain threads until other threads finished their job. This increased the number of live threads at any point in time
* TPL is a new async development paradigm, which aims to reduce the number of active threads by releasing threads temporarily instead of blocking them.
* We talked about the `Thread Pool` and how .net manages the threads that are aimed at background calculations

### Task Parallel Library
* We saw that a `Task` is just box that contains a value of type T and a property that tells us if the value is ready or is it still in progress
* We emphasized that the `Task` itself does not **"do"** anything. The **Thread** is what runs the code. The `Task` is the box where we store the result.
* We saw how to send code to the `Thread Pool` using `Task.Factory.StartNew` and understood that it returns a task as a way to follow the completion of the code that runs in the threadpool
* We saw how to ask the Task to schedule execution of a delegate after it completes, using the `ContinueWith` method
* We saw how to specify **In which thread** we want the continuation to run, to make sure we do not modify visual items in the thread pool
* We saw that `async await` are keywords that replace using `ContinueWith`. In fact, the compiler compiles each `await` into a `ContinueWith`
* We understood that the `await` keyword causes the compiler to split the method into parts, where the first part **actually ends** in the line where the `await` is. The first part runs synchronously and the second part becomes the continuation of the task.

