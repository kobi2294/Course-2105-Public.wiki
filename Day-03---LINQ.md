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
* Conversion operators such as `Cast<T>` do not change the value of each value but expose it as another type

### Aggregation Operators
* We talked about the concept of **Aggregation Operator** which is an operator that turns an enumerable into a single value
* We saw several aggregation operators such as `Count`, `Sum`, `Max`, `Avarage` etc
* We saw that there is an operator that allows all types of aggregations, called `Aggregate`
* We saw the it has 3 different signatures:
   - One simple version that simply applies an aggregation function on each item
   - One more complicated version that defines a seed of a certain type and aggregates the accumulated seed with each value
   - One slightly more sophisticated version that also applies a final projection from the accumulated value to the final result
* We saw a subset of aggregation operators called `Element Operators` that return a single element from the enumerable.
    - `First`, `Last` reutrn the first or last element respectively
    - `First`, `Last` can also take a confition as parameter and then the returned item is the first(last) that fulfils the condition
    - `FirstOrDefault`, `LastOrDefault` return null (or default T) if there is no element that fulfils the condition

### Filterting Operators
* We talked about the concept of **Filtering Operator** which is an operator that turns an enumerable into another enumerable that only exposes a subset of the original values
* We talked about `Skip`, `Take`, `SkipWhile`, `TakeWhile` which returns a partition of the original enumerable
* We talked about `Where` as the ultimate filtering operator, that filters by condition
* `OfType` is an operator that filters items by their type.

### Ordering Operators
* We talked about `OrderBy` and `OrderByDescending` which accept a "key selector" and then return the enumerable ordered by the selected key
* We talked about `ThenBy` and `ThenByDescending` which add a sub-key to the sorting order

### Grouping Operators
* `GroupBy` is an operator that converts an enumerable of items, into an enumerable of groups of items. It accepts a key selector method that selects the key from each item, and the grouping is done by that key.
* Each group is of type `IGrouping<K, T>` where `K` is the type of key that the items where grouped by, and T is the type of items.
* `IGrouping` is an extension of `IEnumerable` so it also represents all the items in the group. You can run `foreach` on an iGrouping and apply all the LINQ methods on it.

### Combine operators
* Combine operators take 2 (or more) enumerables as input and produce an enumerable that mixes them
* One subset of operators are the **Set operators** such as `Union`, `Intersect`, `Except`, `Distinct`
* `Zip` operator produces an enuemrable of tuples, where one item comes from the first enumerable and the other from the second

### Data Structure Producers
* Some operators run over the entire enumerable and place the items into a data structure
* `ToList`, `ToArray`, `ToHashset` produce the respective data structures
* `ToDictionary` produces a dictionary and take a key selector as parameter
* `Lookups` are like dictionaries but each key may have many items, not just one. `ToLookup` is an operator that produces such structure and it also takes a key selector as parameter.







