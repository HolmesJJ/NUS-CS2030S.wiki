## Create CompletableFuture

```
System.out.println("CompletableFuture Start");
        CompletableFuture<String> completableFuture = new CompletableFuture<String>();
        try {
            String result = completableFuture.get();
        } catch (ExecutionException | InterruptedException e) {
            e.fillInStackTrace();
        }
        System.out.println("CompletableFuture Done");
```

## Callback on CompletableFuture
| Method | Parameter Type | Return Type | Description |
| :----: | :----: | :----: | :----: |
| `<U> CompletableFuture<U> thenApply(Function<? super T, ? extends U> fn)` | `Function<? super T, ? extends U> fn` | `CompletableFuture<U>` | Process the result from CompletableFuture and return |
| `CompletableFuture<Void> thenAccept(Consumer<? super T> action)` | `Consumer<? super T> action` | `CompletableFuture<Void>` | Get the result of from CompletableFuture but it will not be procesed |
| `CompletableFuture<Void> thenRun(Runnable action)` | `Runnable action` | `CompletableFuture<Void>` | Do not get the result of from CompletableFuture |

### thenApply
```
System.out.println("CompletableFuture Start");
// Create a CompletableFuture
CompletableFuture<String> cf1 = CompletableFuture.supplyAsync(() -> {
    try {
        Thread.sleep(1000);
    } catch (InterruptedException e) {
        e.fillInStackTrace();
    }
    System.out.println("Hello");
    return "Hello";
});

// Attach a callback to cf1 using thenApply()
CompletableFuture<String> cf2 = cf1.thenApply(x -> {
    try {
        Thread.sleep(1000);
    } catch (InterruptedException e) {
        e.fillInStackTrace();
    }
    System.out.println(x + " World");
    return x + " World";
});

// Attach a callback to cf2 using thenApply()
CompletableFuture<String> cf3 = cf2.thenApply(x -> {
    try {
        Thread.sleep(1000);
    } catch (InterruptedException e) {
        e.fillInStackTrace();
    }
    System.out.println(x + "!");
    return x + "!";
});

// cf3.get() will block the main thread until cf3 is completed
try {
    String result = cf3.get();
    Thread.sleep(1000);
    System.out.println("\"" + result + "\"");
} catch (ExecutionException | InterruptedException e) {
    e.fillInStackTrace();
}
System.out.println("CompletableFuture End");
```

```
// Attach a callback to cf1 using thenAccept()
cf1.thenAccept(x -> {
    try {
        Thread.sleep(1000);
    } catch (InterruptedException e) {
        e.fillInStackTrace();
    }
    System.out.println(x + "!");
});
System.out.println("CompletableFuture End");

// Do not end the main thread immediately,
// otherwise the thread pool used by CompletableFuture
// by default will be closed immediately
try {
    Thread.sleep(5000);
} catch (InterruptedException e) {
    e.fillInStackTrace();
}
System.out.println("Main Thread End");