## Setup Assignment

The goal of this assignment is to get you through the technical requirements of the assignments of this course.
You will not be graded for this assignment. However, we strongly suggest you submit it, to verify that you have all prerequisite ready and you understand all submission instructions before you get into "real" assignments.  

## Working Environment Guide

We have prepared a [technical guide](https://docs.google.com/document/d/1fLAqWWa7ni83FEy5p4L1nuF2rQc2P_rKQxDB5_zO9M4/edit?usp=sharing) with general things you should probably know, especially when working from Windows. Have a look.

## Install Java

Install the Java Development Kit. ([JDK](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html))
Download the installation file from [here](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and run it.

## Make sure that your installation is working

Open up a terminal window, and issue the following commands:

```
java -version

javac -version
```

You should see output similar to:
```
java version "1.8.0_151"
Java(TM) SE Runtime Environment (build 1.8.0_151-b12)
Java HotSpot(TM) Server VM (build 25.151-b12, mixed mode)
```

and
```
javac 1.8.0_71
```

## Write, Compile and Run a simple program

1. Create a file named `HelloWorld.java`
2. Enter the following content:
```java
/**
 * @author Someone
 */
public class HelloWorld {
   /**
    * This is a traditional demo class to demonstrate how to
    *  write, build and run a Java program.
    *
    * @param args command line arguments.
    */
    public static void main(String[] args) {
        for (int i = 0; i < 5; i++) {
            System.out.println("Hi");
        }
    }
}
```
3. Compile the program using: `javac HelloWorld.java`
4. Verify that a corresponding `HelloWorld.class` file is created.
5. Run the compiled program: `java HelloWorld`

You should see the output
```
Hi
Hi
Hi
Hi
Hi
```

## Make sure you understand the Submission Instructions

You will submit your assignments through the [Submission System](http://submit.cs.biu.ac.il)

Please read the general [[Submission Instructions]] for the course. You must follow these instructions for every assignment in this course.

Read and follow the instructions in the [[CodingStyle]] page. 

You may ask questions on [piazza](https://piazza.com/biu.ac.il/spring2019/oop/home).