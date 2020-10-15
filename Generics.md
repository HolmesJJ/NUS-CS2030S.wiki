# Use of Generics
There are three ways to use generics: **Generic Class**, **Generic Interface**, **Generic Method**

## Generic Class
Generic type used in the definition of class is called **Generic Class**, such as: List, Set, Map, etc.

### Templates
```
class [class name] <[Generic wildcard: any letter between A-Z, such as T, E, K, V, etc.]> {
    private [Generic wildcard: any letter between A-Z, such as T, E, K, V, etc.] [variable name]; 
    ....
}
```

### Templates
A normal Generic Class:
```
// When instantiating a generic class, the specific type of T must be specified
public class Generic<T> { 
    // The type of the key variable is T, and T is specified externally
    private final T key;

    // The type of the key parameter of the generic constructor is T, and T is specified externally
    public Generic(T key) { 
        this.key = key;
    }

    // The return value type of the generic method is T, and T is specified externally
    public T getKey() { 
        return key;
    }
}

public static void genericExample() {
    // The type of the parameter passed in must be the same as the generic type parameter, which is Integer.
    Generic<Integer> genericInteger = new Generic<Integer>(123);
    // The type of the parameter passed in must be the same as the generic type parameter, which is String.
    Generic<String> genericString = new Generic<String>("Hello World");
    
    System.out.println("key is " + genericInteger.getKey());
    System.out.println("key is " + genericString.getKey());
}

/* Output */
key is 123
key is Hello World
```

When using generics, if the type of the parameter passed in, the system will make corresponding restriction according to the type of the parameter, then the restriction of generic will take effect. Otherwise, the type of the generic method or variable in the generic class can be defined as any type.

### Example
```
public static void genericExample2() {
    Generic generic1 = new Generic("Hello World");
    Generic generic2 = new Generic(123);
    Generic generic3 = new Generic(123.45);
    Generic generic4 = new Generic(true);

    System.out.println("key is " + generic1.getKey());
    System.out.println("key is " + generic2.getKey());
    System.out.println("key is " + generic3.getKey());
    System.out.println("key is " + generic4.getKey());
}

/* Output */
key is Hello World
key is 123
key is 123.45
key is true
```

Note:
* Generic type parameters can only be **reference types**, not **primitive types**.
* Cannot use the instanceof operation on a generic class defined by the certain type.
```
// Error
if (genericInteger instanceof Generic<Integer>) {
}
```

## Generic Interface