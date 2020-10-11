# Definition
<b>An interface has one and only unimplemented method</b>. @FunctionalInterface is generally used to indicate that the interface is a functional interface. Functional interface is the basis for Java to support functional programming.

# Meaning
JAVA is object-oriented, but for the convenience of writing, it needs to "pass" a method to a method, However, it is not possible to "pass" a method. It just "passes" the object of the implementation class of <b>the interface with one and only abstract method</b>. In this way, a similar transfer method is achieved. In fact, Lambda is an object.