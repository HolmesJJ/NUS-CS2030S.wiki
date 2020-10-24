```
public class LLTest {

    public static void main(String[] args) {

        initExample();
        printExample();
        mapExample();
    }

    public static void initExample() {

        /**
         * Case 1:
         * LazyList<Integer> ll3 = LazyList.makeEmpty();
         * LazyList<Integer> ll2 = new LazyList<Integer>(2,
         *     new Supplier<LazyList<Integer>>() {
         *         @Override
         *         public LazyList<Integer> get() {
         *             return ll3;
         *         }
         *     });
         * LazyList<Integer> ll1 = new LazyList<Integer>(1,
         *     new Supplier<LazyList<Integer>>() {
         *         @Override
         *         public LazyList<Integer> get() {
         *             return ll2;
         *         }
         *     });
         */

        /**
         * Case 2:
         * Further simplify
         */
        LazyList<Integer> ll1 = new LazyList<Integer>(1,
                LazyList.freeze(new LazyList<Integer>(2,
                        LazyList.freeze(LazyList.makeEmpty())
                )));

        /**
         * Case 3:
         * LazyList<Integer> ll1 = new LazyList<Integer>(1,
         *         new Supplier<LazyList<Integer>>() {
         *             @Override
         *             public LazyList<Integer> get() {
         *                 return new LazyList<Integer>(2,
         *                         new Supplier<LazyList<Integer>>() {
         *                             @Override
         *                             public LazyList<Integer> get() {
         *                                 return LazyList.makeEmpty();
         *                             }
         *                         });
         *              }
         *          });
         */

        /**
         * Case 1 = Case 2 ≠ Case 3
         *
         * In case 1 and case 2, ll1, ll2 and ll3 objects will be created fist, but the
         * time-consuming operation in these objects will not be evaluated before
         * the tail() is called.
         *
         * In case 3, only ll1 object will be created fist, ll2 and ll3 will be created
         * when the tail() is called.
         */
        System.out.println("ll1: " + ll1);
        System.out.println("ll1.head(): " + ll1.head());
        System.out.println("ll2 will not be evaluated before the l1.tail() is called");
        System.out.println("ll1.tail(): " + ll1.tail());
        System.out.println("ll1.tail().tail(): " + ll1.tail().tail());
    }

    public static void printExample() {

        /**
         * print ll1.head(), call ll1.tail(), evaluate ll2 at this time,
         * print ll2.head(), call ll2.tail(), evaluate ll3 at this time,
         * ...
         * print ll5.head(), call ll5.tail(), ll6 is empty, end.
         */
        LazyList<Integer> lll = LazyList.intRange(1, 5);
        lll.print();
    }

    public static void mapExample() {

        /**
         * 1. Recursively execute intRange()
         * 2. Recursively execute map()
         *
         * print ll1.head(), call ll1.tail(), evaluate ll2 at this time,
         * print ll2.head(), call ll2.tail(), evaluate ll3 at this time,
         * ...
         * print ll5.head(), call ll5.tail(), ll6 is empty, end.
         */
        LazyList.intRange(1, 5).map(x -> x * x).print();
    }

    public static void filterExample() {

        /**
         * 1. Recursively execute intRange()
         * 2. Recursively execute filter()
         * 3. Recursively execute map()
         *
         * print ll1.head(), call ll1.tail(), evaluate ll2 at this time,
         * print ll2.head(), call ll2.tail(), evaluate ll3 at this time,
         * ...
         * print ll5.head(), call ll5.tail(), ll6 is empty, end.
         */
        LazyList.intRange(1, 5).filter(x -> x % 2 == 0).map(x -> x * x).print();
    }
}

/* Oputput */
// initExample
ll1: head: 1, tail: thunk! nus.cs2030.lazyevaluation.LazyList$$Lambda$16/0x0000000800b95040@7cc355be
ll1.head(): 1
ll2 will not be evaluated before the l1.tail() is called
ll1.tail(): head: 2, tail: thunk! nus.cs2030.lazyevaluation.LazyList$$Lambda$16/0x0000000800b95040@27bc2616
ll1.tail().tail(): **empty**

// printExample
(* 1 (0), 2 (522), 3 (1023), 4 (1536), *)

// mapExample
mapping is executing at 0
mapping is executing at 517
mapping is executing at 1033
mapping is executing at 1535
mapping is executing at 2050
(* 1 (2050), 4 (2570), 9 (3072), 16 (3576), *)

// filterExample
filter is executing at 0
filter is executing at 514
filter is executing at 1015
filter is executing at 1530
filter is executing at 2043
mapping is executing at 2044
mapping is executing at 2559
mapping is executing at 3061
(* 4 (3061), 16 (3582), *)
```