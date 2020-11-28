# Definition
Lambda expression is also called **anonymous function**, usually contain 3 parts:
* Code block
* Expression parameter
* External variable

```
Function<Integer, Integer> addN(int n /* final External variable */) {
    /* Code block */
    Function<Integer,Integer> result = x /* Expression parameter */ -> x + n;
    return result;
}

Function<Integer, Integer> add5 = addN(5);
add5.apply(7);

/* Output */
12
```

## Closure Principle
* Lambda expression is a **closure**. The **closure** will copy external variables and keep them inside the **closure**. If the **closure** is executed asynchronously, even if the external variables are released in the `main()` thread, the variables can still be accessed in the Lambda expression
* Since updating ecternal variables in lambda expressions is not thread safe, external variable must be **final** or **effectively final** (compiler will flag error if they are changed)
* **final** is easier to understand, but how to understand **effectively final**? In the following example, List is a valid final variable. But the problem is that List is a **mutable object**. If the following method is called by multiple threads, concurrency issue will happen.

```
public static void main(String[] args) {

    List<Integer> list = new ArrayList<>();
    Function<Integer, Integer> function = (x) -> {
        list.add(x); /* list is effectively final variable */
        return x;
    };

    for (int i = 0; i < 10; i++) {
        final int x = i;
        Thread t = new Thread(new Runnable() {
            @Override
            public void run() {
                try {
                    Thread.sleep(x * new Random().nextInt(100));
                } catch (Exception e) {

                }
                function.apply(x);
                System.out.println(list);
            }
        });
        t.start();
    }
}

/* Output */
[0]
[0, 4]
[0, 4, 7]
[0, 4, 7, 1]
[0, 4, 7, 1, 2]
[0, 4, 7, 1, 2, 8]
[0, 4, 7, 1, 2, 8, 3]
[0, 4, 7, 1, 2, 8, 3, 9]
[0, 4, 7, 1, 2, 8, 3, 9, 5]
[0, 4, 7, 1, 2, 8, 3, 9, 5, 6]
```

## Memory model



which have two common advantages:
1. Performance optimization
2. Easy to write

## Performance optimization
```
public class Lambda {
    public static void showLog(int level, String message) {
        if (level == 1) {
            System.out.println(message);
        }
    }
 
    public static void main(String[] args) {
        String message1 = "Hello";
        String message2 = "World";
 
        showLog(1, message1 + message2);
    }
}
```

Before calling the showLog method, message1 and message2 will be concatenated together. If level is 1, Hello World will be displayed. If level is not 1, there will be no output. At this time, **the concatenation operation of message1 and message2 is wasteful**.

```
@FunctionalInterface
public interface ILambda {
    String concatMessage();
}


public class Lambda {
    public static void showLog(int level, ILambda message) {
        if (level == 1) {
            System.out.println(message.concatMessage());
        }
    }
 
    public static void main(String[] args) {
        String message1 = "Hello";
        String message2 = "World";
 
        // Lambda expression
        showLog(1, () -> {
            return message1 + message2;
        });
    }
}
```

With the Lambda expression, if the level is 1, the concatMessage method in the interface ILambda will be called, and then the string will be concatenated together. Otherwise, the concatMessage method in the interface ILambda will not be called, and the string will not be concatenated together.
Therefore, Lambda expression can optimize the program to a certain extent.

# Closure
