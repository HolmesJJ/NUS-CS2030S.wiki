# What is Lazy Evaluation
* Computation is postponed, and carried out only upon demand.
* Popular explanation: Do not calculate and return a value immediately for the given expression, but only calculate when the value needs to be used.

# What is Eager Evaluation
* Computation is immediately carried out when the expression is encountered.
* The opposite of Lazy Evaluation is Eager Evaluation, which is a evaluation method found everywhere, such as:`int x = 1;`, `String name = getUserName();`, etc.
* The above expression is evaluated immediately after binding the variable to get the result of the evaluation.

# Demo
### Template
```
Stream.LazyEvaluation.LazyEvaluation.LazyEvaluation...LazyEvaluation.EagerEvaluation
```

### Example
```
public class Person {

    private String name;
    private int score;

    Person(String name, int score) {
        this.name = name;
        this.score = score;
    }

    public String getName() {
        return name;
    }

    public int getScore() {
        return score;
    }
}

public static void eagerAndLazyEvaluationExample() {
    List<Person> persons = List.of(new Person("Oliver", 88), new Person("George", 52), new Person("Harry", 35),
            new Person("Jack", 78), new Person("Jacob", 99), new Person("Noah", 48));

    // Lazy Evaluation
    Stream<Person> personStream = persons.stream().filter(person -> person.getScore() >= 50);
    // Eager Evaluation
    // Take out the value from the stream, and call the evaluation immediately 
    System.out.println(personStream.count());
    // The stream can only be used once, otherwise runtime error will be thrown: 
    // "stream has already been operated upon or closed"
    // System.out.println(personStream.count());
}

/* Output */
4
```

* The whole process is divided into two steps: **filtering** and **counting**.
* To determine whether an operation is Eager Evaluation or Lazy Evaluation, only need to pay attention to its return type. If the return type is Stream or Optional, it is Lazy Evaluation, like **filtering** step; otherwise it is Eager Evaluation, like **counting** step. The ideal way of these operations is to form a Lazy Evaluation chain, and finally use an Eager Evaluation operation to return the desired result.
* The Stream or Optional object returned by the Lazy Evaluation method is not a new collection, but a formula for creating a new collection. Stream or Optional itself does not do any iterative operations. Only when the Eager Evaluation method is called, the real iteration will begin.

# Eager Evaluation VS Lazy Evaluation
### The advantage of Eager Evaluation
* Save memory space and increase execution speed.

```
int x = 5 + 3 * (1 + 5 * 5);
System.out.println(x);
System.out.println(x + 2);
```

* When the first line of code `int x = 5 + 3 * (1 + 5 * 5);` is executed, x is assigned and stored as 83. The space occupied by the expression `5 + 3 * (1 + 5 * 5)` can be released immediately to save memory space. 
* The next two lines of code need to use the value of x when executing. In this case, x can directly use the result 83 of the previous line of code execution instead of the expression `5 + 3 * (1 + 5 * 5)` that needs to be calculated to reduce one calculation process and improve execution efficiency.

### The advantage of Lazy Evaluation
* Avoids unnecessary computation
* Amortizes time complexity (when used with memoization(aka caching))
* Allows for infinite data structures
