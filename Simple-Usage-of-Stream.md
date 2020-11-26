### q1.jshell
```
// Return true if an integer is isPrime
boolean isPrime(int n) {
    return IntStream
        .range(2, n)
        .noneMatch(x -> n % x == 0);
}

// Return a stream of integers of all the factors of an integer
IntStream factors(int x) {
    return IntStream
        .rangeClosed(2, x)
        .filter(d -> x % d == 0);
}

// Return a stream of integers of all the prime factors of an integer
IntStream primeFactorsOf(int x) {
    return factors(x)
        .filter(d -> isPrime(d));
}

// Get the count of all the prime factors of each integer from 1 to n
LongStream omega(int n) {
    return IntStream
        .rangeClosed(1, n)
        .mapToLong(x -> primeFactorsOf(x).count());
}

omega(10).toArray();
/exit
```

### q2.jshell
```
// Use BigInteger class to avoid overflow
// A pair to store 2 elements
class Pair<T, U> {
    T first;
    U second;
    Pair(T first, U second) {
        this.first = first;
        this.second= second;
    }
}

// 0 1
// 1 1
// 1 2
// 2 3
// 3 5
// 5 8
// 8 13
// ...
Stream<BigInteger> fibonacci(int n) {
    return Stream.iterate(
        new Pair<>(BigInteger.ZERO, BigInteger.ONE), pr -> new Pair<>(pr.second, pr.first.add(pr.second)))
        .map(pr -> pr.second).limit(n);
}

fibonacci(5).toArray(BigInteger[]::new);
fibonacci(48).toArray(BigInteger[]::new);
/exit
```

### q3.jshell
```