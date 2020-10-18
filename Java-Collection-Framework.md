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

If we write a Collection class and want to use the `for each` loop, we only need to implement the following conditions:
* The Collection class implements the `Iterable` interface, which requires to return an `Iterator` object;
* Use `Iterator` object to iterate the internal data of the collection.

The key point here is that the Collection class returns an `Iterator` object by calling the iterator() method. **This object itself must know how to traverse this Collection**.

#### Example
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
    rlist.add("Apple");
    rlist.add("Orange");
    rlist.add("Pear");
    for (String s : rlist) {
        System.out.println(s);
    }
}

/* Output */
Pear
Orange
Apple
```