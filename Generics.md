# Usage of Generics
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

When using generics, if the type of the parameter is passed in, the system will make corresponding restriction according to the type of the parameter, then the restriction of generic will take effect. Otherwise, the type of the generic method or variable in the generic class can be defined as any type.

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

The definition and usage of Generic Interface and Generic Class are basically the same.

A normal Generic Interface:
```
public interface IGeneric<T> {
    public T next();
}
```

When the class that implements the Generic Interface does not pass in the type of the parameter:
```
/**
 * The generic declaration needs to be added to the class if the type of the parameter is not passed in, 
 * which is class FruitGeneric<T> implements IGeneric<T> {
 * If the generic is not declared, such as：class FruitGeneric<T> implements IGeneric<T>
 * compilation errors will be thrown："Unknown class"
 */
class FruitGeneric<T> implements IGeneric<T> {
    @Override
    public T next() {
        return null;
    }
}
```

When the class that implements the Generic Interface pass in the type of the parameter, such as String:
```
/**
 * Only one Generic Interface IGeneric<T> is created, 
 * but can pass in different types of parameter for T to form different types of Generator interface.
 * Note: all the T in IGeneric<T>, such as IGeneric<T>，public T next(); must be replaced with String.
 */
public class FruitGeneric implements IGeneric<String> {

    private String[] fruits = new String[]{"Apple", "Banana", "Pear"};

    @Override
    public String next() {
        Random rand = new Random();
        return fruits[rand.nextInt(3)];
    }
}
```

## Generic Method
### Generic Class VS Generic Method
* Generic Class: Specify the specific type of generic when instantiating the class.
* Generic Method: Specify the specific type of generic when calling the method.

Basic introduction of Generic Method
```
/**
 * @param generic     Generic<A> object
 * @return Return     type is A
 * 1. The <A> between public and the return type A can be regarded as declaring this method as a Generic Method.
 * 2. Only method that declare <A> is Generic Method, otherwise, the method that uses the generic type in the Generic Class is not a Generic Method.
 * 3. <A> indicates that the method will use the generic type A, then the generic type A can be used in the method.
 * 4. Generic wildcard can be any letter between A-Z, such as T, E, K, V, etc.
 */
public <A> A getKey(Generic<A> generic) {
    return generic.getKey();
}
```