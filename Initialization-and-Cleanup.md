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

#3. the **This** keyword
Suppose you’re inside a method and you’d like to get the reference to the current object. Since that reference is passed secretly by the compiler, there’s no identifier for it. However, for this purpose there’s a keyword: **this**. The **this** keyword—**which can be used only inside a non-static method**—produces the reference to the object that the method has been called for. You can treat the reference just like any other object reference. Keep in mind that if you’re calling a method of your class from within another method of your class, you don’t need to use **this**. You simply call the method. The current **this** reference is automatically used for the other method. Thus you can say:

    public class Apricot{
     void pick(){}
     void pit(){
        pick();
    }

inside pit(), you could say **this.pick()** but there is no need to do so, the compiler does this for you automatically. the **this** keyword is used only for those special cases in which you need to explicitly use the reference to the current object. for example, it is often used in **return** statements when you want to return the reference to the current object.
    
    public class Leaf{
      int i=0;
      Leaf increment(){
       i++;
       return this;
      }
      void print(){
       System.out.println("i=" +i);
      }
    public static void main(String[] args){
      Leaf x = new Leaf();
      x.increment().increment().increment().print();
      }
    }

because **increment()** returns the reference to the current object via the **this** keyword, multiple operations can easily be performed on the same object.
The this keyword is also useful for passing the current object to another method: 

    //: initialization/PassingThis.java
    class Person {
      public void eat(Apple apple) {
        Apple peeled = apple.getPeeled();
        System.out.println("Yummy");
        }
      }
    class Peeler {
      static Apple peel(Apple apple) {
        // ... remove peel
      return apple; // Peeled
        }
      }
    class Apple {
      Apple getPeeled() { return Peeler.peel(this); }
      }
    public class PassingThis {
      public static void main(String[] args) {
        new Person().eat(new Apple());
      }
    } 
    /* Output:
    Yummy
     *///:~

Apple needs to call Peeler.peel( ), which is a foreign utility method that performs an operation that, for some reason, needs to be external to Apple (perhaps the external method can be applied across many different classes, and you don’t want to repeat the code). To pass itself to the foreign method, it must use **this**.

## calling constructor from another constructor using **this**
Normally, when you say this, it is in the sense of “this object” or “the current object,” and by itself it produces the reference to the current object. In a constructor, the **this** keyword takes on a different meaning when you give it an argument list. It makes an explicit call to the constructor that matches that argument list. Thus you have a straightforward way to call other constructors:

    //: initialization/Flower.java
    // Calling constructors with "this"
    //import static net.mindview.util.Print.*;
    public class Flower {
      int petalCount = 0;
      String s = "initial value";
      Flower(int petals) {
        petalCount = petals;
        print("Constructor w/ int arg only, petalCount= "
          + petalCount);
      }
      Flower(String ss) {
        print("Constructor w/ String arg only, s = " + ss);
    s = ss; }
      Flower(String s, int petals) {
        this(petals);
    //!    this(s); // Can’t call two!
        this.s = s; // Another use of "this"
        print("String & int args");
      }
      Flower() {
        this("hi", 47);
        print("default constructor (no args)");
      }
      void printPetalCount() {
    //! this(11); // Not inside non-constructor!
        print("petalCount = " + petalCount + " s = "+ s);
      }
      public static void main(String[] args) {
        Flower x = new Flower();
        x.printPetalCount();
      }
    } /* Output:
    Constructor w/ int arg only, petalCount= 47
    String & int args
    default constructor (no args)
    petalCount = 47 s = hi
    *///:~

#4. Member Initialization
Java guarantees the variables are initialized before they are being used. if a variable is in a method, then it has to be initialized by the programmer; if a primitive is a field in a class, then it can be initialized by the compiler into a default value.
When you define an object reference inside a class without initializing it to a new object, that reference is given a special value of **null**.
##Order of Initialization
Within a class, the order of initialization is determined by the order that the variables are defined within the class. The variable definitions may be scattered throughout and in between method definitions, but the variables are initialized before any methods can be called—even the constructor.

    //: initialization/OrderOfInitialization.java
    // Demonstrates initialization order.
    // import static net.mindview.util.Print.*;
    // When the constructor is called to create a
    // Window object, you’ll see a message:
    class Window {
      Window(int marker) { print("Window(" + marker + ")"); }
    }
    class House {
      Window w1 = new Window(1); // Before constructor
      House() {
        // Show that we’re in the constructor:
        print("House()");
        w3 = new Window(33); // Reinitialize w3
      }
      Window w2 = new Window(2); // After constructor
      void f() { print("f()"); }
      Window w3 = new Window(3); // At end
    }
    public class OrderOfInitialization {
      public static void main(String[] args) {
        House h = new House();
        h.f(); // Shows that construction is done
      }
    } /* Output:
    Window(1)
    Window(2)
    Window(3)
    House()
    Window(33)
    f()
    *///:~
In House, the definitions of the Window objects are intentionally scattered about to prove that they’ll all get initialized before the constructor is entered or anything else can happen. In addition, w3 is reinitialized inside the constructor.
From the output, you can see that the w3 reference gets initialized twice: once before and once during the constructor call. (The first object is dropped, so it can be garbage collected later.) This might not seem efficient at first, but it guarantees proper initialization

## **static** data initialization
There’s only a single piece of storage for a **static**, regardless of how many objects are created. You can’t apply the **static** keyword to local variables, so it only applies to **fields**. If a field is a **static** primitive and you don’t initialize it, it gets the standard initial value for its type. If it’s a reference to an object, the default initialization value is **null**.
If you want to place initialization at the point of definition, it looks the same as for non-**static**s.

    //: initialization/StaticInitialization.java
    // Specifying initial values in a class definition.
    // import static net.mindview.util.Print.*;
    class Bowl {
      Bowl(int marker) {
        print("Bowl(" + marker + ")");
      }
      void f1(int marker) {
        print("f1(" + marker + ")");
    } }
    class Table {
      static Bowl bowl1 = new Bowl(1);
      Table() {
        print("Table()");
        bowl2.f1(1);
      }
      void f2(int marker) {
        print("f2(" + marker + ")");
      }
      static Bowl bowl2 = new Bowl(2);
    }
    class Cupboard {
      Bowl bowl3 = new Bowl(3);
      static Bowl bowl4 = new Bowl(4);
      Cupboard() {
         print("Cupboard()");
         bowl4.f1(2);
      }
      void f3(int marker) {
        print("f3(" + marker + ")");
    }
      static Bowl bowl5 = new Bowl(5);
    }
    public class StaticInitialization {
      public static void main(String[] args) {
        print("Creating new Cupboard() in main");
        new Cupboard();
        print("Creating new Cupboard() in main");
        new Cupboard();
        table.f2(1);
        cupboard.f3(1);
      }
      static Table table = new Table();
      static Cupboard cupboard = new Cupboard();
    } /* Output:
    Bowl(1)
    Bowl(2)
    Table()
    f1(1)
    Bowl(4)
    Bowl(5)
    Bowl(3)
    Cupboard()
    f1(2)
    Creating new Cupboard() in main
    Bowl(3)
    Cupboard()
    f1(2)
    Creating new Cupboard() in main
    Bowl(3)
    Cupboard()
    f1(2)
    f2(1)
     f3(1)
     *///:~

**Bowl** allows you to view the creation of a class, and **Table** and **Cupboard** have **static** members of **Bowl** scattered through their class definitions. Note that **Cupboard** creates a **non-static Bowl bowl3** prior to the **static** definitions.

From the output, you can see that the **static initialization** occurs only if it’s necessary. If you don’t create a **Table** object and you never refer to **Table.bowl1** or **Table.bowl2**, the static **Bowl bowl1** and **bowl2** will never be created. They are initialized only when the first **Table** object is created (or the first static access occurs). **After that, the static objects are not reinitialized**.

The order of initialization is **statics first**, if they haven’t already been initialized by a previous object creation, and **then the non-static objects**. You can see the evidence of this in the output. To execute main( ) (a static method), the **static_initialization** class must be loaded, and its **static fields table and cupboard** are then initialized, **which causes those classes to be loaded, and since they both contain static Bowl objects, Bowl is then loaded**. Thus, all the classes in this particular program get loaded before main( ) starts. This is usually not the case, because in typical programs you won’t have everything linked together by statics as you do in this example.

To summarize the process of creating an object, consider a class called **Dog**:

1). **Even though it doesn’t explicitly use the static keyword, the constructor is actually a static method**. So the first time an object of type Dog is created, or the first time a static method or static field of class Dog is accessed, the Java interpreter must locate Dog.class, which it does by searching through the classpath.

2). As **Dog.class** is loaded(creating a Class object),all of its static initializers are run. Thus, static initialization takes place only once, as the Class object is loaded for the first time.

3). When you create a new **Dog()**,the construction process for a Dog object first allocates enough storage for a Dog object on the heap.

4). This storage is wiped to zero, automatically setting all the primitives in that Dog object to their default values (zero for numbers and the equivalent for boolean and char) and the references to null.

5). Any initialization that occurs at the point of field definition are executed.

6). Constructors are executed, this might actually involve a fair amount of activity, especially when inheritance is involved.

## Array Initialization
Array: a group of the same type of primitives or objects.
define an array:

    int[] a1; // this is a more sensible way to define an array
or

    int a1[];
The compiler doesn’t allow you to tell it how big the array is. you can use **new** to specify how many elements in the array.

To create storage for the array, you must write an initialization expression. For arrays, initialization can appear anywhere in your code, but you can also use a special kind of initialization expression that must occur at the point where the array is created. This special initialization is a set of values surrounded by curly braces. The storage allocation (the equivalent of using new) is taken care of by the compiler in this case.

    int[] a1 = { 1, 2, 3, 4, 5 };

## Variable argument lists

    class A {}
    public class VarArgs {
     static void printArray(Object[] args) {
         for(Object obj : args)
          System.out.print(obj + " ");
         System.out.println();
      }
      public static void main(String[] args) {
        printArray(new Object[]{
          new Integer(47), new Float(3.14), new Double(11.11)
        });
        printArray(new Object[]{"one", "two", "three" });
        printArray(new Object[]{new A(), new A(), new A()});
      }
     } /* sample output:
    47 3.14 11.11
    one two three
    A@1a46e30 A@3e25a5 A@19821f 
    */

the default behavior (if you don’t define a **toString( )** method for your class) is to print the class name and the address of the object.