# Overview
In this exercise we are going to practice the creation and usage of enumerables.
* How to create an `IEnuemrable<T>`
* How to create an `IEnumerator<T>`
* How to implement IDisposable

# Target
We want to create 2 Enumerables
1. An enumerable (infinite) that enumerates all the positive numbers that are dividable by `n`
2. An enumrable (finite) that is built around another enumerable, that pulls only `count` values out of the original enumerable

# Details and Steps
1. Create a class `MultipliersEnumerator: IEnumerator<int>`
    - Accept a single int parameter `n` in the constructor
    - Implement all the members so that when used, the enumerator provides all the numbers: n*1, n*2, n*3 etc infinitely
    - Make sure to **behave properly** according to the IEnumerator and IDisposable best practices
    - Add a class `MultipliersEnumerable: IEnumerable<int>` that generates the enumerator you have written (it will also accept `n` in the constructor)
    - Test the enumerable using a simple `foreach` loop
2. Create a class `LimiterEnumerator: IEnumerator<int>`
    - Accept 2 parameters in the constructor:
        * source: `IEnumerable<int>`
        * count: int
    - Implement the enumerator so that it pulls items from the source, but no more than count. So the enumeration has 2 ways to end, either the source enumerator ends, or you have already moved next `count` times
    - Again, make sure to **behave properly**, so that when you are disposed, make sure to clean after you (**hint, hint**)
    - Add a class `LimiterEnumerable: IEnumerable<int>` that generates the enumerator you have written.
    - Use both enumerables you have created to create an enumerable that yields the first 10 multiplications of 9 (9, 18, 27, 36 etc...)
    - Finally, use the 2 enumerables you have created to display the "multiplication table" (לוח הכפל)

Enjoy :-)