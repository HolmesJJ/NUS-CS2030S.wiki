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
| `<U> CompletableFuture<U> thenApply(Function<? super T, ? extends U> fn)` | `Function<? super T, ? extends U> fn` | `CompletableFuture<U>` | Process the result of CompletableFuture |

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