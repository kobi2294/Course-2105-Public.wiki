# Homework 1 - Before LINQ
## Overview
In this exercise we will practice how to create our own **LINQ**like operators. We will create `Skip`, `SkipUntil` and `Alternate`

## Steps
* Create a **Skip** operator with the following signature: `IEnumerable<T> Skip<T>(this IEnumerable<T> source, int count)`
    - The result enumerable will skip the first **count** items and will yield the rest of them
* Create a **SkipUntil** operator with the following signature: `IEnumerable<T> SkipUntil<T>(this IEnumerable<T> source, Func<T, bool> condition)`
    - The operator will run the condition on the items of the source, until the first time the condition returns true. 
    - For example, if the source is [1, 2, 3, 4, 5, 6] calling `.SkipUntil(i => i % 3 == 0)` will return [3, 4, 5, 6]. It will skip all items until one of them is dividable by 3.
* **Challange** Create an **Alternate** operator that that receives 2 enumerables and yields items alternating between the sources. So one item from source1 and then one item from source 2. It should stop as soon as one of the sources is completed; 
   - Hint, you can not solve this with `foreach` because you need to run 2 loops in parallel. So you need to explicitly generate enumerators.

