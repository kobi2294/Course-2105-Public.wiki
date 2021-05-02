# Exercise 1 - Generics

1.	Create a new console application named GenericApp.
2.	Create a generic interface named IMultiDictionary<K,V> defined as follows:
`public interface IMultiDictionary<K, V> {`

   `void Add(K key, V value);`

   `bool Remove(K key);`

   `bool Remove(K key, V value);`

   `void Clear();`

   `bool ContainsKey(K key);`

      `bool Contains(K key, V value);`

   `IEnumerable<K> Keys { get; }`

   `IEnumerable<V> Values { get; }`

      `int Count { get; }`

`}`

3. Implement a class `MultiDictionary` that implements the interface
    - Use `Dictionary<K, LinkedList<V>>` internally to help you 
