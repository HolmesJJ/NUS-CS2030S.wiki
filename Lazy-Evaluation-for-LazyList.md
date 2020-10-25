```
public class LLTest {

    public static void main(String[] args) {

        initExample();
        printExample();
        mapExample();
    }

    public static void initExample() {

        /**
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
         * Further simplify
         */
        // Step 1:
        LazyList<Integer> ll1 = new LazyList<Integer>(1,
                // Step 6:
                () -> new LazyList<Integer>(2, LazyList::makeEmpty));

        /**
         * Only ll1 object will be created fist, ll2 and ll3 will be created
         * when the tail() is called.
         */
        // Step 2:
        System.out.println("ll1: " + ll1);
        // Step 3:
        System.out.println("ll1.head(): " + ll1.head());
        // Step 4:
        System.out.println("ll2 will not be evaluated before the l1.tail() is called");
        // Step 5:
        System.out.println("ll1.tail(): " + ll1.tail());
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
ll1: head: 1, tail: thunk! nus.cs2030.lazyevaluation.LLTest$$Lambda$16/0x0000000800b95040@7cc355be
ll1.head(): 1
ll2 will not be evaluated before the l1.tail() is called
ll1.tail(): head: 2, tail: thunk! nus.cs2030.lazyevaluation.LLTest$$Lambda$21/0x0000000800b96840@3941a79c

// printExample
(* 1 print executing (0), 2 print executing (509), 3 print executing (1012), 4 print executing (1516), *)

// mapExample
intRange executing (0) mapping executing (5) (* 1 print executing (6), 
intRange executing (1037) mapping executing (1037) 4 print executing (1037), 
intRange executing (2064) mapping executing (2064) 9 print executing (2064), 
intRange executing (3090) mapping executing (3090) 16 print executing (3090), 
intRange executing (4105) mapping executing (4105) *)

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