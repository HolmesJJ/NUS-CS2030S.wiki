The meaning of functional programming:
1. Simplify the codes and improve coding efficiency
2. Reduce performance wastes


## Functor
A functor is a `Generic Type` that contains a thing (also known as payload), and provides a `Constructor` (make), and a `map()` method that transforms the payload.

### Functor Laws
| Law | Description | Explanation |
| :----: | :----: | :----: |
| Identity | `make(t).map(x -> x).equals(make(t))` | `make(t)`: t <br /> `make(t).map(x -> x)`: t |
| Associativity | `make(t).map(f).map(g).equals(make(t).map(f.andThen.g))` | `make(t)`: t <br /> `make(t).map(f)`: f(t) <br /> `make(t).map(f).map(g)`: g(f(t)) <br /><br /> `make(t)`: t <br /> f.andThen.g: g(f(x)) <br /> `make(t).map(f.andThen.g)`: g(f(t)) |

### Functors in Java
| Class | Constructor | Method |
| :----: | :----: | :----: |
| `Optional<T>` | `of()` | `map()` |
| `Stream<T>` | `of()` | `map()` |
| `ArrayList<T>` | `Arrays.asList()` | None (Can be provided as following example below) |
| `Function<T, U>` | Java’s assignment of Lambda expression | `andThen()` |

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

#### `Constructor` and `map()` of `Function<T, U>`
```
// The Constructor is Java’s assignment of Lambda expression
Function<Boolean, String> boolStringFunc = v -> v ? "hello" : "goodbye";

// the map() method is andThen()
boolStringFunc.andThen(String::length);
```
