#1. Method Overloading
## definition
>in Java and C++, the constructor is a factor to force overloading of method names
Overloading is essential to allow the same method name to be used with different arguments types
Overloading is a must for constructors, and it is a general convenience and can be used with any methods

    class Tree{
     int height;
     Tree(){
       print("planting a seedling");
       height=0;
    } // this is a (default) constructor
     Tree(int inih){
       height=inih;
       print("creating a new Tree that is"+
        height+" feet tall");
    } // this is a method overloading
the above example shows: overloading allows you to use the same name for both.

## distinguishing overloaded methods
the rule for Java to distinguish the overloaded methods is: each overloaded method must take a unique list of argument types. (even the ordering of the arguments in the list is sufficient).

    public class OverloadingOrder {
      static void f(String s, int i) {
        print("String: " + s + ", int: " + i);
    }
      static void f(int i, String s) {
        print("int: " + i + ", String: " + s);
    }

## overloading with primitives
A primitive can be automatically promoted from a smaller type to a larger one, and this can be slightly confusing in combination with overloading.If your argument is wider, then you must perform a narrowing conversion with a cast. if you do not do so, the compiler will issue an error message

#2. Default Constructors
default constructor <==> no-arg constructor, used to create a default object. if you create a class without constructors, the compiler will automatically create a default constructor for you.

    class Bird {}
    public class DefaultConstructor {
      public static void main(String[] args) {
        Bird b = new Bird(); // Default!
      }
    }
if you create one, then the complier would NOT create the default constructor for you.