# Iterator
* All the Java Collection classes can use `for each` loop, `List`, `Set` and `Queue` will iterate each element, `Map` will iterate each key. Take `List` as an example:
```
List<String> list = List.of("Apple", "Orange", "Pear");
for (String s : list) {
    System.out.println(s);
}
```

* In fact, the Java compiler does not know how to traverse the `List`. The reason why the above code can be compiled is because the compiler rewrites the `for each` loop to a normal `for` loop through `Iterator`:
```
for (Iterator<String> iterator = list.iterator(); it.hasNext();) {
     String str = iterator.next();
     System.out.println(str);
}
```

## Methods defined by Iterator
| Method | Return Type | Description |
| :----: | :----: | :----: |
| `hasNext()` | boolean | If the next element in the collection can be iterated, it returns true |
| `next()` | E | Return the next element of the iteration. Note: If there is no next element, NoSuchElementException will be thrown |
| `remove()` | void | Remove the next element |

## Usage of Iterator

### Case 1: `while` loop
```
ArrayList<String> list = new ArrayList<String>();
list.add("a");
list.add("b");
list.add("c");
System.out.println(list);
Iterator<String> iterator = list.iterator();
while (iterator.hasNext()) {
    String next = iterator.next();
    System.out.println(next);
}

/* Output */
[a, b, c]
a
b
c
```

### Case 2: `for` loop
```
ArrayList<String> list = new ArrayList<String>();
list.add("a");
list.add("b");
list.add("c");
System.out.println(list);
for (Iterator<String> iterator = list.iterator(); iterator.hasNext();) {
    String next = iterator.next();
    System.out.println(next);
}
/* Output */
[a, b, c]
a
b
c
```

### Case 3: Clear all elements in the Collection
```
ArrayList<String> list = new ArrayList<String>();
list.add("a");
list.add("b");
list.add("c");
System.out.println(list);
Iterator<String> iterator = list.iterator();
while (iterator.hasNext()) {
    iterator.next();
    iterator.remove();
}
System.out.println(list);
/* Output */
[a, b, c]
[]
```

### Case 4: Iterable

If we write a Collection class and want to use the `for each` loop, we only need to implement the following conditions:
* The Collection class implements the `Iterable` interface, which requires to return an `Iterator` object;
* Use `Iterator` object to iterate the internal data of the collection.

The key point here is that the Collection class returns an `Iterator` object by calling the iterator() method. **This object itself must know how to traverse this Collection**.

### Example
```
class ReverseList<T> implements Iterable<T> {

    private List<T> list = new ArrayList<>();

    public void add(T t) {
        list.add(t);
    }

    @Override
    public Iterator<T> iterator() {
        return new ReverseIterator(list.size());
    }

    class ReverseIterator implements Iterator<T> {
        int index;

        ReverseIterator(int index) {
            this.index = index;
        }

        @Override
        public boolean hasNext() {
            return index > 0;
        }

        @Override
        public T next() {
            index--;
            return ReverseList.this.list.get(index);
        }
    }
}

public static void iteratorExample() {
    ReverseList<String> rlist = new ReverseList<>();
    rlist.add("a");
    rlist.add("b");
    rlist.add("c");
    for (String s : rlist) {
        System.out.println(s);
    }
}

/* Output */
[a, b, c]
a
b
c
```

### Note
* When using `Iterator`, **do not** change the number of elements of the Collection using the Collection methods such as `add()` and `remove()`, otherwise the structure of the `Iterator` will be destroyed.

#### Remove the element using Collection method
```
List<String> list = new ArrayList<String>();
list.add("a");
list.add("b");
list.add("c");

Iterator<String> iterator = list.iterator();
while (iterator.hasNext()) {
    // Get the element from the Collection
    String str = iterator.next();
    if ("b".equals(str)) {
        // Remove the element using Collection method remove()
        list.remove(str);
    } else {
        System.out.print(str + " ");
    }
}
System.out.println("\nAfter removing the element \"b\": " + list);

/* Output */
a 
After removing the element "b": [a, c]
```

After using the Collection method `remove()`, the structure of the `Iterator` is destroyed and the traversal is stopped.

#### Remove the element using `Iterator` method
```
List<String> list = new ArrayList<String>();
list.add("a");
list.add("b");
list.add("c");

Iterator<String> iterator = list.iterator();
while (iterator.hasNext()) {
    // Get the element from the Collection
    String str = iterator.next();
    if ("b".equals(str)) {
        // Remove the element using Iterator method remove()
        iterator.remove();
    } else {
        System.out.print(str + " ");
    }
}
System.out.println("\nAfter removing the element \"b\": " + list);

/* Output */
a c
After removing the element "b": [a, c]
```

After using the `Iterator` method `remove()`, the iterator continues to traverse the elements.