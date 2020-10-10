```
/**
 * Java8 Functional Interface -- Single Abstract Method (SAM)
 * When a method with SAM as a parameter is called, a Lambda expression can be used as this parameter.
 * From the principle of SAM, in this interface, only one method needs to be implemented,
 * but there are exceptions as below:
 *     1. private methods, default methods and static methods do not affect the contract of the 
 *        functional interface, feel free to use them.
 *     2. Methods Object can be overrided, such as equals, toString, hashcode, etc.
 */

@FunctionalInterface
public interface FITest {

    int test(int param);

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

    String toString();
    
    boolean equals(Object object);
    
    int hashCode();
}
```