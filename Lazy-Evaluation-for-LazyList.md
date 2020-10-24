```
public class LLTest {

    public static void main(String[] args) {

        LazyList<Integer> l1 = new LazyList<Integer>(1,
                LazyList.freeze(new LazyList<Integer>(2,
                        LazyList.freeze(LazyList.makeEmpty())
                ))
        );

        // LazyList<Integer> l2 = new LazyList<Integer>(2, LazyList.freeze(LazyList.makeEmpty()));
        System.out.println("l1: " + l1);
        System.out.println("l1.head(): " + l1.head());
        System.out.println("l2 will not be evaluated before the l1.tail() is called");
        System.out.println("l1.tail(): " + l1.tail());
        System.out.println("l1.tail().tail(): " + l1.tail().tail());
    }
}

/* Oputput */
l1: head: 1, tail: thunk!nus.cs2030.lazyevaluation.LazyList$$Lambda$16/0x0000000800b95040@7cc355be
l1.head(): 1
l2 will not be evaluated before the l1.tail() is called
l1.tail(): head: 2, tail: thunk!nus.cs2030.lazyevaluation.LazyList$$Lambda$16/0x0000000800b95040@27bc2616
l1.tail().tail(): **empty**

```