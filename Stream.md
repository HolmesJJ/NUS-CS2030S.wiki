## Create Stream

1. Create an empty Stream object
```
Stream stream = Stream.empty();
```

2. Created by the of method in Stream:

Usage: Easy to test the code
```
Stream<String> stream = Stream.of("A", "B", "C", "D");
// forEach() method is equivalent to inner loop
// Can pass in a method reference that conforms to the 
// void accept(T t) of the Consumer interface:
stream.forEach(System.out::println);

/* Output */
A
B
C
D
```

3. Create Stream based on array or collection

Prerequisite: [Serial Stream VS Parallel Stream](https://github.com/HolmesJJ/NUS-CS2030S/wiki/Serial-Stream-VS-Parallel-Stream)
* For array, Stream can be obtained by directly calling the Arrays.stream() method.
* For Collection (List, Set, Queue, etc.), Stream can be obtained by directly calling the stream() method.
```
// Get the serial Stream object
Stream<String> arrayStream = Arrays.stream(new String[] { "A", "B", "C", "D" });
// Get the serial Stream object
Stream<String> listStream = Arrays.asList("a", "b", "c", "d").stream();
// Get the parallel Stream object
Stream<String> parallelListStream = Arrays.asList("w", "x", "y", "z").parallelStream();

arrayStream.forEach(System.out::println);
listStream.forEach(System.out::println);
parallelListStream.forEach(System.out::println);

/* Output */
A
B
C
D

a
b
c
d

y
z
x
w
```

**Creating a Stream by Method 2 and method 3 are all by converting an existing sequence into a Stream, so its elements are fixed.**

