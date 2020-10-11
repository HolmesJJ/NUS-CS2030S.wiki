# @FunctionalInterface
This annotation can be used for the definition of an interface. Once the annotation is used to define the interface, the compiler will force to check whether the interface has one and only abstract method, otherwise an error will be reported. But this annotation is not necessary, as long as it conforms to the definition of a functional interface, then this interface is a functional interface.

```
/**
 * When a method with SAM as a parameter is called, a Lambda expression can be used as this parameter.
 * According to the principle of SAM, in this interface, only one method needs to be implemented,
 * but there are exceptions as below:
 *     1. private methods, default methods and static methods do not affect the contract of the 
 *        functional interface, feel free to use them.
 *     2. Object public methods can be overrided, such as equals, toString, hashcode, etc.
 */

@FunctionalInterface
public interface FITest<T> {

    void test(T t);

    // this is a static method
    static void test1() {

    }

    // this is a private method
    private void test2() {

    }

    // this is a private method
    private void test3() {

    }

    // this is a default method
    default void test4() {

    }

    // this is a default method
    default void test5() {

    }

    // Imitate Consumer class
    default FITest<T> andThen(FITest<T> after) {
        Objects.requireNonNull(after);
        return (T t) -> {
            // Call the accept method of current Consumer object
            test(t);
            // Call the accept method of next Consumer object
            after.test(t);
        };
    }

    String toString();

    boolean equals(Object object);

    int hashCode();
}
```

## Implement:
```
FITest<Integer> fITest1 = x -> {
    System.out.println("1: " + x);
};
FITest<Integer> fITest2 = x -> {
    System.out.println("2: " + (x + 1));
};
FITest<Integer> fITest3 = x -> {
    System.out.println("3: " + (x + 2));
};
FITest<Integer> fITest4 = x -> {
    System.out.println("4: " + (x + 3));
};

// Case 1 == Case 2
// test(1) and test(2) are the sign of the beginning, then call FITest object from left to right
// fITest1 -> fITest2 -> fITest3 -> fITest4
// Case 1:
FITest<Integer> f2 = fITest1.andThen(fITest2);
FITest<Integer> f3 = f2.andThen(fITest3);
FITest<Integer> f4 = f3.andThen(fITest4);
f4.test(1);

// Case 2:
fITest1.andThen(fITest2).andThen(fITest3).andThen(fITest4).test(2);

// Case 3:
fITest1.andThen(fITest1).andThen(fITest1).andThen(fITest1).test(3);
```

## Output:
```
// Case 1:
1: 1
2: 2
3: 3
4: 4

// Case 2:
1: 2
2: 3
3: 4
4: 5

// Case 3:
1: 3
1: 3
1: 3
1: 3
```