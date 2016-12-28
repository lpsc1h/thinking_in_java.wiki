#1. Method Overloading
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
the above example shows: overloading allows you to use the same name for both