# Generic Type Parameter T, E, K, V

* T, E, K, and V are all Generic Type Parameters, there is no difference, just a symbol meaning by convention.
* Defined by capital letters A, B, C, D, ... X, Y, Z are all Generic Type Parameters, T and A are the same, T is just the meaning of the name.

| Symbol  | Description |
| :----: | :----: |
| T | A specific java **type**|
| K, V  | **Key, Value** in the java |
| E | **Element**|

```
public class Generic<T> { 

    private final T key;

    public Generic(T key) { 
        this.key = key;
    }
}
```
and
```
public class Generic<A> { 

    private final A key;

    public Generic(A key) { 
        this.key = key;
    }
}
```
Replacing T with A makes no difference in the execution effect, but T stands for **type** by convention, so it is better to follow the convention, which increases the readability of the code.

If need to define multiple Generic Type Parameters, such as key (K) and value (V) Generic Type Parameters in Map:
```
public interface MyMap<K, V> {

    public K getKey();
    public V getValue();
}

public class MyMapImpl<K, V> implements MyMap<K, V> {

    private K key;
    private V value;

    public MyMapImpl(K key, V value) {
        this.key = key;
        this.value = value;
    }

    @Override
    public K getKey()   { return key; }

    @Override
    public V getValue() { return value; }
}

public static void myMapExample() {
    MyMap<String, Integer> mp1 = new MyMapImpl<String, Integer>("Even", 0);
    MyMap<String, String>  mp2 = new MyMapImpl<String, String>("Hello", "World");
    MyMap<Integer, Integer> mp3 = new MyMapImpl<Integer, Integer>(123, 456);

    System.out.println(mp1);
    System.out.println(mp2);
    System.out.println(mp3);
}

/* Output */
key: Even, value: 0
key: Hello, value: World
key: 123, value: 456
```

# Generic Wildcard ?

* ? is not a Generic Type Parameter
* ? is not a Generic Type Parameter
* ? is not a Generic Type Parameter
* ? is similar with Number, String, Integer, etc. they are all actual types.
* ? can be regarded as the parent of all types, like Object.

| Symbol  | Description |
| :----: | :----: |
| ? | Uncertain java type |

## Bounded Wildcard and Unbounded Wildcard
| Symbol  | Description |
| :----: | :----: |
| ? | Unbounded Wildcard, only the methods in the Object class can be used |
| `<? extends T>` | Upper Bounded Wildcard |
| `<? super T>` | Lower Bounded Wildcard |

## Why use Bounded Wildcard?

### Example:

There is the **Fruit class**, and its extended class **Apple class**.
```
class Fruit {
}

class Apple extends Fruit {
}
```

Then there is a simple container: **Plate class**. A generic "thing" can be put on the plate. Then the plate can do two simple actions: "put" and "take", which are set() and get() methods.

```
class Plate<T> {
    private T item;

    public Plate(T item) {
        this.item = item;
    }

    public void set(T item) {
        this.item = item;
    }

    public T get() {
        return item;
    }
}
```

If we define a "Fruit Plate", logically the apple can be put on fruit plate. Unfortunately, the compiler does not allow this operation.
```
Plate<Fruit> plate = new Plate<Apple>(new Apple());

// Compilation error: "Plate with apples" cannot be converted to "Plate with fruits".
```

In fact, the logic of the compiler is:
* Apple **IS-A** Fruit
* Plate with apples **NOT-IS-A** Plate with fruits

Even if there is an inheritance relationship between the things (Apple and Fruit) in the container (Plate), there is no inheritance relationship between the containers (Plate with apples and Plate with fruits). That is because Generic is [Invariant](https://github.com/HolmesJJ/NUS-CS2030S/wiki/Contravariant,-Covariant-and-Invariant).

Therefore, we need to use **Bounded Wildcards <? extends T> and <? super T>** to make the relationship between "Plate with apples" and " and "Plate with fruits".

## Upper Bounded Wildcard

The following code is "Upper Bounded Wildcard":
```
Plate<？ extends Fruit>
```
Popular explanation: 
* => A plate that can put **Fruit** and everything that is **extended from Fruit**.
* => A plate that can put **any Fruits**.
* The biggest difference between `Plate<? extends Fruit>` and `Plate<Apple>` is: `Plate<? extends Fruit>` is the super class of Plate<Fruit> and Plate<Apple>.
* This means that we can assign the "Plate with apples" to the "Plate with fruits".
```
Plate<? extends Fruit> plate = new Plate<Apple>(new Apple());
```

If we extend Fruit and Apple, Food includes Fruit and Meat, Fruit includes Apple and Banana, Meat includes Pork and Beef, and Apple includes Green Apple and Red Apple.
```
// Level 1
class Food{}

// Level 2
class Fruit extends Food{}
class Meat extends Food{}

// Level 3
class Apple extends Fruit{}
class Banana extends Fruit{}
class Pork extends Meat{}
class Beef extends Meat{}

// Level 4
class RedApple extends Apple{}
class GreenApple extends Apple{}
```

In this system, the Upper Bounded Wildcard `Plate<? extends Fruit>` covers the blue area in the figure below.
<img width="788" alt="upper_bounded_wildcard" src="https://user-images.githubusercontent.com/62185825/96277678-2bc3cd80-1007-11eb-9691-fbe39e3406b2.png">
