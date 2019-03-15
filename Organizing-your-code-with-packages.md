## How should your project look like

You are not required to define and use packages throughout your exercises. However, since your code will get more and more complex, containing few dozens of classes, you may want to organize your classes into packages, as programmers do "in the real world". 

In Java, the packaging system is intertwined within the directory hierarchy of your project. In other words, the directory hierarchy corresponds to- and defines the packages. Both your code files (`.java`) and your binary files (`.class`) must reside in a directory hierarchy that reflects the package names you declare and use in your Java code. 

A package is basically a directory containing classes or other packages. The code files in that directory must declare that they belong to the package, using the statement `package package_name;` in the first line of the file. `package_name` must also be the name of the directory containing this file. The package reflect a deeper hierarchy - for example the package `gui.shapes.squares`, containing the classes `Square` and `Cube`, reflect the following directory hierarchy:
```
> gui 
   > shapes
      > squares
         > Square.java
         > Cube.java  
```

### Using classes from other packages 

Now, the fully-qualified name of a class includes its package full name, e.g. `gui.shapes.squares.Square`. When using the Square class in a code that is not part its package, we must use its fully-qualified name or import it first. Read more about [[Using Packages]].
  
   