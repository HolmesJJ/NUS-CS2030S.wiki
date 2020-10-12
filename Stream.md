## Create Stream

1. Create an empty Stream object
```
Stream stream = Stream.empty();
```

2. Created by the of method in Stream:
* Usage: Easy to test the code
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
* Prerequisite: [Serial Stream VS Parallel Stream](https://github.com/HolmesJJ/NUS-CS2030S/wiki/Serial-Stream-VS-Parallel-Stream)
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

4. Based on Supplier
* The Stream created based on Supplier will continuously call the Supplier.get() method to generate the element. This kind of Stream does not save any elements, but **algorithms**, which can be used to represent infinite sequences. Therefore, Stream almost not takes up space, each element is calculated in real time when it is used.
* For **an infinite sequence**, if directly call forEach() or count(), the system will enter an infinite loop since this sequence can never be calculated. Therefore, the correct way is to convert the infinite sequence into a finite sequence first, for example, use the **limit()** method can intercept the first few elements of the infinite sequence so that it is converted into a finite sequence, then call forEach() or count() on this finite sequence.

```
/* Randomly generate integers in the interval [0,10) and print */
Stream<Integer> randomStream = Stream.generate(() -> new Random().nextInt(10));
// Note: The infinite sequence must be converted to a finite sequence before printing:
randomStream.limit(5).forEach(System.out::println);

/* Output */
1
3
7
8
7
```

5. Primitive Types
```
// Convert int[] array into IntStream:
IntStream is = Arrays.stream(new int[] { 1, 2, 3 });
// Convert double[] array into DoubleStream:
DoubleStream ds = Arrays.stream(new double[] { 1, 2, 3 });
// Convert long[] array into LongStream:
LongStream ls = Arrays.stream(new long[] { 1, 2, 3 });

is.forEach(System.out::println);
ds.forEach(System.out::println);
ls.forEach(System.out::println);

/* Output */
1
2
3
4.0
5.0
6.0
7
8
9
```
