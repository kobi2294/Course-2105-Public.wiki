## Day 01 - Generics, Delegates
### Projects:
|     |     |
| --- | --- |
| [Fun With Generics](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2001/FunWithGenerics) | Touching the hard points of .net Generics: Constraints, Covariance and Inference  | 
| [Exercise 1 Solution](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2001/Exercise1Solution) | Solution to the first class exercise | 
| [Fun With Delegates](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2001/FunWithDelegates) | A tour of te evolution of delegates through .net versions | 

### Generics
* The purpose of Generics
* Memory structure in .net: about the stack, heap, static memory and the code memory region
* Value types vs Reference types
* About Boxing and Unboxing
* Generic Constraints
    * How to create interface constraint
* Generic Inference
* The common interfaces on .net
    - `IEnumerable<T>` and `IEnumerator<T>` - For enumeration sequences
    - `ICollection<T>` - For in memory collections allowing to add and remove items
    - `IList<T>` - Adding numeric indices to collections
    - `ISet<T>` - Collections that are actually sets - allowing to check if a member exists in a set
    - `IDictionary<K, T> - For collections of values stored by specific indices
    - `IComparable<T>` and `IComparer<T>` - Allowing to compare a value to another one, or allowing a third object to compare the other two
    - `IEquatble<T>` - For objects that can be checked for equality to other objects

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