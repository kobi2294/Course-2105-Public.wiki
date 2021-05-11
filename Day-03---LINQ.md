## Day 03 - LINQ
### Projects:
|     |     |
| --- | --- |
| [Introduction to LINQ](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2003/IntroductionToLinq) | A variety of Linq examples  | 

### Anonymous types
* We intruduced the concept of anonymous types
* We saw how to create an instance of anonymous type by using object initializer
* We saw an alternative to anonymous type by using named tuples (tuples with named items)
* We saw how to use tuple deconstructors `(string firstName, string lastName) = ("Bill", "Gates")`
* We also saw that in .net 5 there is a new concept called `record` which is a reference type that only holds **init only** properties

### Generation methods
* We saw that the `Enumerable` type contains some generator methods, which are methods that create lazy enumerables
* We talked about `Enumerable.Range` which generate sequentials number between start and finish values
* We talked about `Enumerable.Repeat` which generates an enumerable repeating the same value `n` times

### Projection methods
* We talked about the concept of **Projection Operators**
* We saw the `Select` Operator which projects a each value to a new value
* We saw that `Select` has a variation where the projection method also accepts the index of each element
* We saw that `SelectMany` is another projection operator that also `flattens` an enumerable of enumerables

### Aggregation Operators
* We talked about the concept of **Aggregation Operator** which is an operator that turns an enumerable into a single value
* We saw several aggregation operators such as `Count`, `Sum`, `Max`, `Avarage` etc
* We saw that there is an operator that allows all types of aggregations, called `Aggregate`
* We saw the it has 3 different signatures:
   - One simple version that simply applies an aggregation function on each item
   - One more complicated version that defines a seed of a certain type and aggregates the accumulated seed with each value
   - One slightly more sophisticated version that also applies a final projection from the accumulated value to the final result

### Filterting Operators
* We talked about the concept of **Filtering Operator** which is an operator that turns an enumerable into another enumerable that only exposes a subset of the original values
* We talked about `Skip`, `Take`, `SkipWhile`, `TakeWhile` which returns a partition of the original enumerable



### Equatable and Comparable
* We have created a class `Person` that implements `IComparable<Person>` thus providing it with a default order
* We have created a special `Person Comparer` that implements an alternative order
* We sorted an array of people once by the natural order and once by the alternative order
* We have implemented logic to check for equalities between two `Person` objects

### Collections in .NET
* We have discussed the various types of collections that we have in .net and what they are specifically good for
    - `List<T>` - Ordered collection that allows Fast random access by index (O(1)), avarage modification (o(1), O(N)), and slow find operations (O(N))
    - `Dictionary<K, T>` - Store items by keys instead of indices. random access by key: O(1) (or very close to, depends on hashing algorithm) Add and remove like `List`. Find operations are O(1) by key and O(N) by value
    - `HashSet<T>` - Very fast access, modifications, and find, but do not support order (no notion of index).
    - `LinkedList<T>` - Allows to add and remove items quickly but random access falls to O(N)
    - We have also discussed `SortedSet`, `SortedList`, `SortedDictionary`, `Stack` and `Queue` briefly

### Delegates in .NET
* We talked about the fact that a delegate inludes a function pointer and a reference to the target instance
* We have seen how we declared delegates in .net 1 using the `delegate` keyword.
* We have seen how to instantiate a new delegate ".net 1" style
* We have seen how .net 2 allowed us to remove the `new` keyword when creating a new delegate
* We have seen how .net 2 allowed us to create anonymous methods
* We briefly touched the concept of "Closure" where the variables in the scope where the function is defined are captured in an auto generated class
* We moved on to .net 3 and used lambda expressions instead of anonymous methods
* Finally we used the .net 4 `Action` and `Func` classes instead of declaring a delegate type

### Events
* We talked about `Multicast` delegates that allow to chain a collection of delegates into a single instance
* We talked about the immutablity of the Delegate instance
* We used the same concept to create `event`
* We have discussed a possible memory leak when using events and how to avoid it