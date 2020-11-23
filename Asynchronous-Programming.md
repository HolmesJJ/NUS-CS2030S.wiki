# Definition
Asynchrony is to run a task that allows the program to continue without waiting for the evaluation completion of this task.

Four ways to implement asynchronous programming
* Runnable
* Callable
* Thread

### Runnable
```
public static void main(String[] args) {

    final long START_TIME = System.currentTimeMillis();

    System.out.println("Main Thread Start");
    System.out.println("Main Thread Id : " + Thread.currentThread());

    Runnable runnable = new Runnable() {
        @Override
        public void run() {
            System.out.println("Runnable Thread Start");
            System.out.println("Runnable Thread Id : " + Thread.currentThread());
            try {
                Thread.sleep(3000);
            } catch (InterruptedException e) {
                e.fillInStackTrace();
            };
            System.out.println("Hello World");
            System.out.println("Runnable Thread End");
        }
    };

    Thread t = new Thread(runnable);
    t.start();

    // Busy waiting
    // Do not end the main thread immediately,
    // otherwise the thread pool used by CompletableFuture
    // by default will be closed immediately
    while (t.isAlive()) {
        try {
            System.out.println("CompletableFuture Processing in other thread... (" +
                    (System.currentTimeMillis() - START_TIME) + ")");
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            e.fillInStackTrace();
        }
    }

    System.out.println("Main Thread End");
}

/* Output */
Main Thread Start
Main Thread Id : Thread[main,5,main]
Runnable Thread Start
Runnable Thread Id : Thread[Thread-0,5,main]
CompletableFuture Processing in other thread... (22)
CompletableFuture Processing in other thread... (1038)
CompletableFuture Processing in other thread... (2041)
Hello World
Runnable Thread End
Main Thread End
```

### Callable
```
public static void main(String[] args) {

    final long START_TIME = System.currentTimeMillis();

    System.out.println("Main Thread Start");
    System.out.println("Main Thread Id : " + Thread.currentThread());

    ExecutorService es = Executors.newSingleThreadExecutor();

    Future<String> f = es.submit(new Callable<String>() {
        @Override
        public String call() {
            System.out.println("Runnable Thread Start");
            System.out.println("Runnable Thread Id : " + Thread.currentThread());
            try {
                Thread.sleep(3000);
            } catch (InterruptedException e) {
                e.fillInStackTrace();
            };
            System.out.println("Hello World");
            System.out.println("Runnable Thread End");
            return "Hello World";
        }
    });

    // Busy waiting
    // Do not end the main thread immediately,
    // otherwise the thread pool used by CompletableFuture
    // by default will be closed immediately
    while (!f.isDone()) {
        try {
            System.out.println("CompletableFuture Processing in other thread... (" +
                    (System.currentTimeMillis() - START_TIME) + ")");
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            e.fillInStackTrace();
        }
    }

    System.out.println("Main Thread End");
}

/* Output */
Main Thread Start
Main Thread Id : Thread[main,5,main]
Runnable Thread Start
Runnable Thread Id : Thread[pool-1-thread-1,5,main]
CompletableFuture Processing in other thread... (26)
CompletableFuture Processing in other thread... (1040)
CompletableFuture Processing in other thread... (2041)
Hello World
Runnable Thread End
Main Thread End
```

### Thread
```