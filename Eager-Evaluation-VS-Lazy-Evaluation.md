# What is Lazy Evaluation
* Popular explanation: Do not calculate and return a value immediately for the given expression, but only calculate when the value needs to be used.

# What is Eager Evaluation
* The opposite of Lazy Evaluation is Eager Evaluation, which is a evaluation method found everywhere, such as:`int x = 1;`, `String name = getUserName();`, etc.
* The above expression is evaluated immediately after binding the variable to get the result of the evaluation.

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
    // The stream can only be used once, otherwise runtime error will be thrown: "stream has already been operated upon or closed"
    System.out.println(personStream.count());
}

/* Output */
4
```

The whole process is divided into two steps: **filtering** and **counting**.

To determine whether an operation is Eager Evaluation or Lazy Evaluation, only need to pay attention to its return type. If the return type is Stream, it is Lazy Evaluation, like **filtering** step; otherwise, it is Eager Evaluation, like **counting** step. The ideal way of these operations is to form a Lazy Evaluation chain, and finally use an Eager Evaluation operation to return the desired result.

