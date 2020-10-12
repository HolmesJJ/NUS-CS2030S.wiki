# Definition
* Simplify the judgment processing of null value in Java to prevent NPE (NullPointerException).
* Optional actually encapsulates a variable and it contains an attribute ```value```, which is the value of this variable.
```
/* Optional source code */
public final class Optional<T> {

    private final T value; // the value of the encapsulated variable
    ...
}
```
# Brief Introdction
```
public class Person {

    private String name;

    Person(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }
}

/** 
 * This is a method to get the person's name. 
 * To prevent NullPointerException, must check whether the Person object 
 * is null before returning the name.
 */

/* Before Java 8 */
public static String getName(Person person) {
    if (person == null) {
        return "unknown";
    }
    return person.getName();
}

/* From Java 8 */
public static String getName(Person person) {
    return Optional.ofNullable(person).map(p -> p.getName()).orElse("unknown");
}
```
# Detail Introdction

## Create Optional
```
/* Optional source code */
public final class Optional<T> {

    private static final Optional<?> EMPTY = new Optional<>();

    private final T value;

    private Optional() {
        this.value = null;
    }

    private Optional(T value) {
        this.value = Objects.requireNonNull(value);
    }

    public static<T> Optional<T> empty() {
        @SuppressWarnings("unchecked")
        Optional<T> t = (Optional<T>) EMPTY;
        return t;
    }

    public static <T> Optional<T> of(T value) {
        return new Optional<>(value);
    }

    public static <T> Optional<T> ofNullable(T value) {
        return value == null ? empty() : of(value);
    }
    ...
}
```
From the Optional source code:
* The two constructor methods are private, so it is impossible to create Optional objects with ```new Optional()```.
* The Optional class provides three static methods ```empty()```, ```of(T value)```, ```ofNullable(T value)``` to create an Optional object.

1. Create an empty Optional object
```
Optional optional = Optional.empty();
```

2. Create an Optional object based on a non-null value
* The value must be non-null, otherwise NullPointerException will be thrown.
```
Optional optional = Optional.of("optional"); 
```

3. Create an Optional object based on a nullable value
* The value can be null. If the value is null, the returned result is the same as Optional.empty().
```
Optional optional = Optional.ofNullable(null);
```

