# Java Collections Interview Questions

## General Concepts

- **What are Collection related features in Java 8?**
- **What is Java Collections Framework?**  
  List out some benefits of Collections framework?
- **What is the benefit of Generics in Collections Framework?**
- **What are the basic interfaces of Java Collections Framework?**

## Interface Design

- **Why Collection doesn’t extend `Cloneable` and `Serializable` interfaces?**
- **Why `Map` interface doesn’t extend `Collection` interface?**

## Iterators and Traversal

- **What is an Iterator?**
- **What is the difference between `Enumeration` and `Iterator` interface?**
- **Why is there no method like `Iterator.add()` to add elements to the collection?**
- **Why doesn't `Iterator` have a method to get the next element directly without moving the cursor?**
- **What is the difference between `Iterator` and `ListIterator`?**
- **What are different ways to iterate over a list?**
- **What do you understand by iterator fail-fast property?**
- **What is the difference between fail-fast and fail-safe?**
- **How to avoid `ConcurrentModificationException` while iterating a collection?**
- **Why are there no concrete implementations of `Iterator` interface?**
- **What is `UnsupportedOperationException`?**

## Maps and Hashing

- **How does `HashMap` work in Java?**
- **What is the importance of `hashCode()` and `equals()` methods?**
- **Can we use any class as a `Map` key?**
- **What are different Collection views provided by `Map` interface?**
- **What is the difference between `HashMap` and `Hashtable`?**
- **How to decide between `HashMap` and `TreeMap`?**

## Lists and Arrays

- **What are similarities and differences between `ArrayList` and `Vector`?**
- **What is the difference between Array and `ArrayList`? When would you use Array over `ArrayList`?**
- **What is the difference between `ArrayList` and `LinkedList`?**
- **Which collection classes provide random access to their elements?**

## Specialized Collections

- **What is `EnumSet`?**
- **Which collection classes are thread-safe?**
- **What are concurrent Collection Classes?**
- **What is `BlockingQueue`?**
- **What is `Queue` and `Stack`, list their differences?**

## Utility Classes and Interfaces

- **What is the `Collections` class?**
- **What are `Comparable` and `Comparator` interfaces?**
- **What is the difference between `Comparable` and `Comparator`?**
- **How can we sort a list of objects?**
- **While passing a collection as an argument to a function, how can we ensure the function won't modify it?**
- **How can we create a synchronized collection from a given collection?**
- **What are common algorithms implemented in the Collections Framework?**

## Performance and Best Practices

- **What is Big-O notation? Give some examples.**
- **What are best practices related to the Java Collections Framework?**

## Miscellaneous

- **What is Java `PriorityQueue`?**
- **Why can’t we write code like `List<Number> numbers = new ArrayList<Integer>();`?**
- **Why can’t we create a generic array, like `List<Integer>[] array = new ArrayList<Integer>[10];`?**