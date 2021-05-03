## Day 02 - Enumerables and Extension methods

### Projects:
|     |     |
| --- | --- |
| [Fun With Enumerables](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2002/FunWithEnumerables) | Understanding how `IEnumerable` and `IEnumerator` work  | 
| [Exercise 2 Solution](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2002/Exercise2Solution) | Solution to exercise 2 on Enumerables | 
| [Fun With Extension Methods](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2002/FunWithExtMethods) | Demonstration of how to use extension methods | 
| [Fun Before LINQ](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2002/FunBeforeLinq) | Introduction to lazy enumerables, `yield return` and examples of LINQlike operators | 


## Delegates - Continued
* We talked about `MulticastDelegate` this a chain of delegates with the same signature. 
    - Invoking multicast delegate runs them one after the other.
    - You can chain delegates using the `+=` operator
* We Saw the `event` keyword that allows us to implement the observer pattern more naturally
* We discussed the danger of memory leaks that may be caused by using events without unsubscribing them when they are no longer needed


## Enumerators and Enumerables
* We saw how to create an enumerator
    - Implementing `IEnumerator<T>` which includes a `Current` property, a `MoveNext` method and a `Reset` method (that should not be used)
    - We also needed to implement the non-generic `IEnumerator` for backwards compatibility
    - We also needed to implement the `IDisposable` interface to make sure the enumrator cleans after itself when it is done
* We saw that an enumerable is simply a factory of enumerators
    - We implemented the `IEnumerable<T>` and `IEnumerable` interfaces that basically simply generate new enumerators
* We saw that running a `foreach` is just a syntactic sugar for creating an enumerator, looping over it using `while(enumerator.MoveNext())` and using the `Current`. We also saw that foreach calls `Dispose` at the end of the loop.
* we created some sample enumerator of our own


## Extension Methods
* We saw that an extension method is just an alternative syntax for calling static method
* To mark a method as `extension method` we add the keyword `this` to the first argument
* The method then looks like it **belongs** to the first argument but its really just a fancy syntax that does the same thing

## Lazy Enumerables and LINQ operators
* We understood the lazy nature of enumerators, where they simply "calculate" the next item, only when they are asked to `MoveNext`
* We saw that we can use the keyword `yield return` to write an enumerator as a method and let the compiler build the actual enumerator by itself
* We saw the "methphorically", `yield return` looks like the method returns more than once, where each time it returns the next item in the enumerable. 
* we saw that the code in `yield return` methods only starts to run when you do a `foreach` on the enumerable. 
* We saw that every time the `foreach` asks for the next item, the code continiues from where it stopped in the last execution
* Finally we saw how to combine *Generics*, *Delegates*, *Enumerable* and *Extension Methods* to create some cool operators (methods) that allow us to perform various operations of lazy enumerables. Just like LINQ does.


