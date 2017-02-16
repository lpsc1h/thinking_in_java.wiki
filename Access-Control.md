#1. Introduction
   The levels of access control from “most access” to “least access” are **public, protected, package access (which has no keyword), and private**, then how the components in the lib are bundled together into a cohesive library unit? This is controlled with the **package** keyword in Java, and the access specifiers are affected by whether a class is in the same package or in a separate package.      

#2. Package: the lib unit
   A package contains a group of classes, under the same **namespace**.
   for example, there is a utility lib in java organized under the namespace **java.util**; and one of the classes is **Arraylist**, One way to use an **ArrayList** is to specify the full name **java.util.ArrayList**.

     java.util.ArrayList list = new java.util.ArrayList();    
   