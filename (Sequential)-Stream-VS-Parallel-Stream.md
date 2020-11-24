# Definition of Parallel Stream
Parallel Stream provides parallel processing of streams, implemented by Fork/Join framework. It is an implementation of asynchronous programming.

# Fork/Join Framework
The Fork/Join framework is a parallel execution framework provided in Java7. Its strategy is to **Divide-and-Conquer**, which is to divide a large task into many small subtasks, and then merge the results after the subtasks are executed.

<img width="788" alt="upper_bounded_wildcard" src="https://user-images.githubusercontent.com/62185825/100043358-42e8ad00-2e48-11eb-9588-c6296e5dc33f.png">

### Simple Example
```
public static void main(String[] args) {

    System.out.println("Main Thread Start");
    System.out.println("Main Thread Id : " + Thread.currentThread());

    sequentialStream();
    parallelStream();

    System.out.println("Main Thread End");
}

public static void sequentialStream() {
    long start = System.currentTimeMillis();
    IntStream.rangeClosed(1, 10).forEach(x -> {
        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            e.fillInStackTrace();
        }
        System.out.println(x + " Sequential Stream Id : " + Thread.currentThread());
    });
    long end = System.currentTimeMillis();
    System.out.println("Sequential Stream: " + (end - start));
}

public static void parallelStream() {
    long start = System.currentTimeMillis();
    IntStream.rangeClosed(1, 10).parallel().forEach(x -> {
        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            e.fillInStackTrace();
        }
        System.out.println(x + " Parallel Stream Id : " + Thread.currentThread());
    });
    long end = System.currentTimeMillis();
    System.out.println("Parallel Stream: " + (end - start));
}

/* Output */
Main Thread Start
Main Thread Id : Thread[main,5,main]
1 Sequential Stream Id : Thread[main,5,main]
2 Sequential Stream Id : Thread[main,5,main]
3 Sequential Stream Id : Thread[main,5,main]
4 Sequential Stream Id : Thread[main,5,main]
5 Sequential Stream Id : Thread[main,5,main]
6 Sequential Stream Id : Thread[main,5,main]
7 Sequential Stream Id : Thread[main,5,main]
8 Sequential Stream Id : Thread[main,5,main]
9 Sequential Stream Id : Thread[main,5,main]
10 Sequential Stream Id : Thread[main,5,main]
Sequential Stream: 10057
4 Parallel Stream Id : Thread[ForkJoinPool.commonPool-worker-3,5,main]
2 Parallel Stream Id : Thread[ForkJoinPool.commonPool-worker-27,5,main]
6 Parallel Stream Id : Thread[ForkJoinPool.commonPool-worker-23,5,main]
8 Parallel Stream Id : Thread[ForkJoinPool.commonPool-worker-9,5,main]
3 Parallel Stream Id : Thread[ForkJoinPool.commonPool-worker-19,5,main]
10 Parallel Stream Id : Thread[ForkJoinPool.commonPool-worker-31,5,main]
5 Parallel Stream Id : Thread[ForkJoinPool.commonPool-worker-13,5,main]
7 Parallel Stream Id : Thread[main,5,main]
1 Parallel Stream Id : Thread[ForkJoinPool.commonPool-worker-17,5,main]
9 Parallel Stream Id : Thread[ForkJoinPool.commonPool-worker-5,5,main]
Parallel Stream: 1019
Main Thread End
```

The syntax difference between sequentialStream and parallelStream is small. From the execution result, the sequentialStream is output in order, while the parallelStream is output out of order; parallelStream takes **one-fifth** of execution time of sequentialStream.
<br />
In the above code, the `forEach` method will create different subtasks to operate each element, which will be processed by the ForkJoinPool mentioned above.

### View and Update the number of default thread pools of ForkJoinPool
View
```
ForkJoinPool.commonPool().getParallelism()
```
Update
```
// By setting the system property during program run
System.setProperty("java.util.concurrent.ForkJoinPool.common.parallelism", "4")
// or Including the following flag when running the program
-Djava.util.concurrent.ForkJoinPool.common.parallelism = {n}
```

# Thread Safety

### Simple Example
```
public static void main(String[] args) {

    List<Integer> sequentialList = new ArrayList<>();
    List<Integer> parallelList = new ArrayList<>();

    IntStream.range(0, 1000).forEach(sequentialList::add);
    IntStream.range(0, 1000).parallel().forEach(parallelList::add);

    System.out.println("Sequential List size: " + sequentialList.size());
    System.out.println("Parallel List size: " + parallelList.size());
}

/* Output */
Sequential List size: 1000
Parallel List size: 778
```

The operations executed in `parallel().forEach()` are **not thread safe**. If you need thread safety, you can do the following:

