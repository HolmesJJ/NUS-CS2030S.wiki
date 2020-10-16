# Generic Type Parameter T, E, K, V

* T, E, K, and V are all Generic Type Parameters, there is no difference, just a symbol meaning by convention.
* Defined by capital letters A, B, C, D, ... X, Y, Z are all Generic Type Parameters, T and A are the same, T is just the meaning of the name.

| Symbol  | Meaning |
| :----: | :----: |
| T | A specific java **type**|
| K V  | **Key, Value** in the java |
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

If need to define multiple Generic Type Parameters, such as, key (K) and value (V) Generic Type Parameters in Map:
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