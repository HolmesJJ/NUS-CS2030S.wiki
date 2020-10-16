# Usage of Generics
There are three ways to use generics: **Generic Class**, **Generic Interface**, **Generic Method**

## Generic Class
Generic type used in the definition of class is called **Generic Class**, such as: List, Set, Map, etc.

### Note
* Generic type parameter can be any letter between A-Z, such as T, E, K, V, etc.

### Template
```
class [class name] <[Generic type parameter: any letter between A-Z]> {
    private [Generic type parameter: any letter between A-Z] [variable name]; 
    ....
}
```

### A normal Generic Class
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
    // The type of the argument passed in must be the same as the generic type parameter, which is Integer.
    Generic<Integer> genericInteger = new Generic<Integer>(123);
    // The type of the argument passed in must be the same as the generic type parameter, which is String.
    Generic<String> genericString = new Generic<String>("Hello World");
    
    System.out.println("key is " + genericInteger.getKey());
    System.out.println("key is " + genericString.getKey());
}

/* Output */
key is 123
key is Hello World
```

### Note
* When using generics, if the generic type parameter is defined, the restriction of generic will take effect. Otherwise, the type of the Generic Method or variable in the Generic Class can be defined as any type.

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

### Note
* Generic type parameter can only be **reference type**, not **primitive type**.
* Cannot use the instanceof operation on a generic class defined by the certain type.
```
// Error
if (genericInteger instanceof Generic<Integer>) {
}
```

## Generic Interface
The definition and usage of Generic Interface and Generic Class are basically the same.

### A normal Generic Interface
```
public interface IGeneric<T> {
    public T next();
}
```

### When the class that implements the Generic Interface does not define the generic type parameter
```
/**
 * The generic declaration needs to be added to the class if the generic type parameter is not defined, 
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

### When the class that implements the Generic Interface defines the generic type parameter, such as String
```
/**
 * Only one Generic Interface IGeneric<T> is created, 
 * but the generic type parameter T can be defined as different types to form different types of Generator interface.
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

### Note
* The <T> between public and the return type T can be regarded as declaring this method as a Generic Method.
* Only method that declare <T> is Generic Method, otherwise, it is not a Generic Method.
* <T> indicates that the method will use the generic type T, then the generic type T can be used in the method.
* Generic type parameter can be any letter between A-Z, such as T, E, K, V, etc.
* If the generic type parameter in the Generic Method and the Generic Class are both T, these two Ts are different.

### A normal Generic Method
```
public <T> T getKey(Generic<T> generic) {
    // return type is T, which is the same as the generic type parameter of Generic<T>
    return generic.getKey();
}
```