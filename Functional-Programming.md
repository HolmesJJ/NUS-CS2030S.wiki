The meaning of functional programming:
1. Simplify the codes and improve coding efficiency
2. Reduce performance wastes


## Functor
A functor is a **Generic Type** that contains a thing (also known as payload), and provides a **Constructor** (`make()`, also known as `of()`), and a `map()` method that transforms the payload.

### Functor Laws
| Law | Description | Explanation |
| :----: | :----: | :----: |
| Identity | `make(t).map(x -> x).equals(make(t))` | `make(t)`: t <br /> `make(t).map(x -> x)`: t |
| Associativity | `make(t).map(f).map(g).equals(make(t).map(f.andThen.g))` | `make(t)`: t <br /> `make(t).map(f)`: f(t) <br /> `make(t).map(f).map(g)`: g(f(t)) <br /><br /> `make(t)`: t <br /> f.andThen.g: g(f(x)) <br /> `make(t).map(f.andThen.g)`: g(f(t)) |

### Functor in Java
| Class | Constructor | Method |
| :----: | :----: | :----: |
| `Optional<T>` | `of()` | `map()` |
| `Stream<T>` | `of()` | `map()` |
| `ArrayList<T>` | `Arrays.asList()` | None (Can be provided as following example below) |
| `Function<T, U>` | Java’s assignment of Lambda expression | `andThen()` |
| `CompletableFuture<T>` | `runAsync()`, `supplyAsync()`, `failedFuture()`, `completedFuture()`, etc. | `thenApply()` |

#### `map()` of `ArrayList<T>`
```
<T,U> ArrayList<U> map(ArrayList<T> list, Function<T,U> f) {
    ArrayList<U> result = new ArrayList<>();
    for (T item: list) {
        result.add(f.apply(item));
    }
    return result;
}
```

#### `filter()` of `ArrayList<T>`
```
<T> ArrayList<T> list(Predicate<T> p, List<T> list) {
    ArrayList<T> result = new ArrayList<>();
    for (T item : list) {
        if (p.test(item)) {
            result.add(item);
        }
    }
    return result;
}
```

#### `Constructor` and `map()` of `Function<T, U>`
```
// The Constructor is Java’s assignment of Lambda expression
Function<Boolean, String> boolStringFunc = v -> v ? "hello" : "goodbye";

// the map() method is andThen()
boolStringFunc.andThen(String::length);
```

### Features of Functor
* Functor is a container.
* The general convention of Functional Programming is that the functor has a Constructor `of()` to generate a new container.
* Functor contains the value, which is passed in by the Constructor `of()`.
* Functor has a `map()` method, which maps each value in the container to another container.
* The calculations in Functional Programming are all done by Functor and do not directly operate the value in the Functor.
* The functor itself has an external interface (`map()` method). The function passed in via the interface (`map()` method) is the operator to change the value in the Functor.

## Monad
A Monad is a **Parametrized Type** that contains a thing, along with a **Constructor** (`of()`, also known as `unit()`), and a method `flatmap()` (also known as `bind()`).

### Monad Laws
| Law | Description | Explanation |
| :----: | :----: | :----: |
| Left Identity | `of(t).flatMap(f)` == f(t) | `of(t)`: t <br /> `of(t).flatMap(f)`: f(t) |
| Right Identity | `of(t).flatMap(x -> of(x)).equals(of(t))` | `of(t)`: t <br /> `of(t).flatMap(x -> of(x))`: t (f(t) = t) |
| Associativity | `of(t).flatMap(f).flatMap(g).equals(of(t).flatMap(x -> f(x).flatMap(g)))` | `of(t)`: t <br /> `of(t).flatMap(f)`: f(t) <br /> `of(t).flatMap(f).flatMap(g)`: g(f(t)) <br /><br /> `of(t)`: t <br /> `x -> f(x).flatMap(g))`: g(f(x)) <br /> `of(t).flatMap(x -> f(x).flatMap(g))`: g(f(t)) |

#### Right Identity Example
```
/**
 * t: [Arrays.asList("A", "B"), Arrays.asList("C", "D"), Arrays.asList("E", "F")]
 * f: x -> of(x) ===> List<String> -> Stream<List<String>>
 * of(t).flatMap(x -> of(x)) == of(t)
 */
public static void rightIdentityExample() {
    Stream<List<String>> stream = Stream.of(
            Arrays.asList("A", "B"),
            Arrays.asList("C", "D"),
            Arrays.asList("E", "F")
    );
    System.out.println(stream.collect(Collectors.toList()));

    Stream<List<String>> stream2 = Stream.of(
            Arrays.asList("A", "B"),
            Arrays.asList("C", "D"),
            Arrays.asList("E", "F")
    );
    Stream<List<String>> stream3 = stream2
            .flatMap(new Function<List<String>, Stream<List<String>>>() {
                @Override
                public Stream<List<String>> apply(List<String> strings) {
                    return Stream.of(strings);
                }
            });
    System.out.println(stream3.collect(Collectors.toList()));
}

/* Output */
[[A, B], [C, D], [E, F]]
[[A, B], [C, D], [E, F]]
```

#### Associativity Example
```
public static void associativityExample() {
    /**
     * of(t).flatMap(f).flatMap(g)
     */
    Stream<List<String>> stream = Stream.of(
            Arrays.asList("A", "B"),
            Arrays.asList("C", "D"),
            Arrays.asList("E", "F")
    );
    Stream<String> stream2 = stream
            .flatMap(new Function<List<String>, Stream<String>>() {
                @Override
                public Stream<String> apply(List<String> strings) {
                    return strings.stream();
                }
            }).flatMap(new Function<String, Stream<String>>() {
                @Override
                public Stream<String> apply(String strings) {
                    return Stream.of(strings);
                }
            });
    System.out.println(stream2.collect(Collectors.toList()));

    /**
     * of(t).flatMap(x -> f(x).flatMap(g))
     */
    Stream<List<String>> stream3 = Stream.of(
            Arrays.asList("A", "B"),
            Arrays.asList("C", "D"),
            Arrays.asList("E", "F")
    );
    Stream<String> stream4 = stream3
            .flatMap(new Function<List<String>, Stream<String>>() {
                @Override
                public Stream<String> apply(List<String> strings) {
                    Stream<String> s = strings.stream();
                    return s.flatMap(new Function<String, Stream<String>>() {
                        @Override
                        public Stream<String> apply(String strings) {
                            return Stream.of(strings);
                        }
                    });
                }
            });
    System.out.println(stream4.collect(Collectors.toList()));
}

/* Output */
[A, B, C, D, E, F]
[A, B, C, D, E, F]
```

### Monad in Java
| Class | Constructor | Method |
| :----: | :----: | :----: |
| `Optional<T>` | `of()` | `flatMap()` |
| `Stream<T>` | `of()` | `flatMap()` |
| `ArrayList<T>` | `Arrays.asList()` | None (Can be provided as following example below) |
| `CompletableFuture<T>` | `runAsync()`, `supplyAsync()`, `failedFuture()`, `completedFuture()`, etc. | `thenCompose()` |

#### `flatMap()` of `ArrayList<T>`
```
<T,U> ArrayList<U> flatmap(Function<T, List<U>> f, List<T> list) {
    ArrayList<U> result = new ArrayList<>();
    for (T items : list) {
        result.addAll(f.apply(items));
    }
    return result;
}
```