Due date: June 4th, 2017. 23:59.

# Block Removal, Lives and Scores

## Introduction

In this assignment we are back to working on the Arkanoid game.

We will continue where we left of on [Assignment 3](Assignment-3), so please re-read that assignment (and your code for it) if you are not sure about the details.

As in the previous assignments, the size of the screen should be `800 x 600`.

We will be adding the following capabilities:

* Removing blocks when they are hit.
* "Killing" the player when all the balls fall of the screen.
* Keeping score.
* Keeping track of number of lives.
* a few additional features.

In terms of object-oriented techniques, the main new technique we will be using is the `Listener` pattern (also called `Observer`).  You can also use inheritance if you find use for it.

Finally, in this assignment you will create an executable `jar` file, that will contain your compiled code in a single file instead of spread out over many `.class` files.

## Part 0: Code Organization Into Packages

By this point, your project probably has a non-trivial number of classes.  You may want to organize them into **packages**.  Java packages provide a mechanism of grouping related pieces of code together, and separating less-related ones. For example, in your project you could have separate packages for classes that are related to the geometry primitives (Point, Circle, Rectangle), the collision detection part, the different sprites, and so on.

You can learn more about the Java packaging mechanism [here](http://docs.oracle.com/javase/tutorial/java/package/index.html).

Note that you are not required to use packages, but are strongly encouraged to. Packages are an important tool in organizing your code, and its a good idea to understand them and practice their use.

When using packages the use of `*.java` in the compilation command is no longer enough. To avoid listing all the java files manually, the compiler provides a way to get the list of files it needs to compile from a file. Combining this together with a handy **linux `find` command**, creates a way of compiling all files, ignoring the internal structure of our source folder. Here is an example of how the combination of these commands will look:

```sh
# write into sources.txt, the path to all java files inside src folder and any sub folder it may contain
find src -name "*.java" > sources.txt
# compile all files that are listed in sources.txt file
javac @sources.txt 
```

Remember that you still need to provide the other compiler flags.

## Part 1 -- Removing Blocks

An essnetial part of the game is to remove blocks that are hit by the ball.

We will begin with the `Game` class from assignment 3:

```java
public class Game {
   private SpriteCollection sprites;
   private GameEnvironment environment;

   public void addCollidable(Collidable c);
   public void addSprite(Sprite s);
   
   // Initialize a new game: create the Blocks and Ball (and Paddle) 
   // and add them to the game.
   public void initialize();
   
   // Run the game -- start the animation loop.
   public void run();
}
```

Currently, the method `initialize()` creates the board game (and populates the `SpriteCollection` and the `GameEnvironment`), and the `run()` method contains a loop that makes a Ball (or several Balls) bounce around the screen.

In order to remove a Block `b` from the game, the following things need to happen:
* `b` should be removed from the `SpriteCollection`.
* `b` should be removed from the `GameEnvironment`.

Add the methods `removeCollidable(Collidable c)` and `removeSprite(Sprite s)` to the `Game` class,
and the method `public removeFromGame(Game game)` to the Block class.

We should now be able to remove a Block `b` from a Game `g` by calling `b.removeFromGame(g)`.

But who will call this method? The method needs to be be called when a ball hits a block, so a good candidate is to call
the `removeFromGame(g)` from within the `hit(...)` method of `Block`. However, notice that we need to supply the remove method
with a `Game` parameter -- which we do not have access to inside the `hit` method. While we could add Game as a member of Block,
this performs a tight couplign between the `Block` and the `Game` classes, and it is also not very flexible.

We will use the `Listener` pattern to decouple the notification of hitting a block from the action to be performed when a block is hit.

The `HitNotifier` interface indicate that objects that implement it send notifications when they are being hit:

```java
public interface HitNotifier {
   // Add hl as a listener to hit events.
   void addHitListener(HitListener hl);
   // Remove hl from the list of listeners to hit events.
   void removeHitListener(HitListener hl);
}
```

Objects that want to be notified of hit events, should implement the `HitListener` interface, and register themselves with a HitNotifier object using its `addHitListener` method.

```java
public interface HitListener {
   // This method is called whenever the beingHit object is hit.
   // The hitter parameter is the Ball that's doing the hitting.
   void hitEvent(Block beingHit, Ball hitter);
}

```

Modify `Block` so that it implements the `HitNotifier` interface. Make sure to also add a `notifyHit(Ball hitter)` method to `Block`, which will be called whenever a `hit()` occurs, and notifiers all of the registered HitListener objects by calling their `hitEvent` method.

```java
public class Block implements Collidable, Sprite, HitNotifier {
   List<HitListener> hitListeners;

   // ... implementation

   private notifyHit(Ball hitter) {
      // Make a copy of the hitListeners before iterating over them.
      List<HitListener> listeners = new ArrayList<HitListener>(this.hitListeners);
      // Notify all listeners about a hit event:
      for (HitListener hl : listeners) {
         hl.hitEvent(this, hitter);
      }
   }

   // Notice that we changed the hit method to include a "Ball hitter" parameter -- update the
   // Collidable interface accordingly.
   Velocity hit(Ball hitter, Point collisionPoint, Velocity currentVelocity) {
      // ... as before.
      this.notifyHit(hitter);
   }

}

```

```
NOTE: why did we copy all the elements before iterating in the notifyAll method?
---------------------------------------------------------------------------------
This is needed because we may be calling the removeHitListener or the addHitListener
method inside the notifyHit method. This means that the hitListeners list will be
changed while it is being iterated -- which will cause an exception. For this reason,
we chose to perform the iteration on a copy of the list instead.

(You probably want to do the same when iterating over the elements of the
SpriteCollection and GameEnvironment classes)
```

### Simple test
In order to see if our listener is working, lets implement a simple HitListener that prints a message to the screen whenever a block is hit.

```java
public class PrintingHitListener implements HitListener {
   public void hitEvent(Block beingHit, Ball hitter) {
      System.out.println("A Block with " + beingHit.getHitPoints() + " points was hit.");
   }
}
```

Change the `initialize()` method of `Game` to create a `PrintingHitListener`, and add it to all the blocks that are being created.
Run a game and verify that you indeed see the message being printed to the console whenever a block is hit.

### Block removal

Now that the infrastructure is in place, we move on to implementing the actual block removal.
We need a HitListener that will remove blocks that are being hit. This notifier needs to hold a reference to the Game object, in order to be able to remove blocks from it. We will also use the notifier to keep track of the remaining number of blocks, so that we could recognize when no more blocks are available.

```java
// a BlockRemover is in charge of removing blocks from the game, as well as keeping count
// of the number of blocks that remain.
public class BlockRemover implements HitListener {
   private Game game;
   private Counter remainingBlocks;

   public BlockRemover(Game game, Counter removedBlocks) { ... }

   // Blocks that are hit and reach 0 hit-points should be removed
   // from the game. Remember to remove this listener from the block
   // that is being removed from the game.
   public void hitEvent(Block beingHit, Ball hitter) { ... }
}
```

`Counter` is a simple class that is used for counting things:

```java
public class Counter {
   // add number to current count.
   void increase(int number);
   // subtract number from current count.
   void decrease(int number);
   // get current count.
   int getValue();
}
```

Notice that the Counter is passed to the BlockRemover on its constructor, and so it can
also be accessed from outside of the BlockRemover.

Modify the Game class to include a member of type `Counter`, keeping track of the number of remained (or removed) blocks.
Implement the BlockRemover, create a BlockRemover object that holds a reference to the counter, and register the block remover object as a listener to all the blocks. 
Run a game, and verify that blocks that reach 0 hit-points are indeed being removed.
Now, change the `run()` method of Game so that it will exit (`return`) when no more blocks are available. Note that once you created a GUI window, your program will not terminate until you release/close the window. When you are done with your program and want to terminate, you should call the `gui.close()` method that will clear the GUI resources and close the window.


Run a game and verify that it works.

## Part 2 -- "Killing" the player when all the balls fall from the screen

Now that we can remove blocks, it is time to make the game more "fair" and allow the player
to "die" as well. We will need to identify when a ball reaches the bottom of the screen, and remove it from the game. When all the balls reach the bottom of the screen, we need to end the game (return from the `run` method).

We will again use the Listener pattern. We will create a HitListener called `BallRemover` that will be in charge of removing balls, and updating an availabe-balls counter. 
Create a special block that will sit at (or slightly below) the bottom of the screen, and will function as a "death region".  Register the BallRemover as a listener of the death-region block, so that BallRemover will be notified whenever a ball hits the death-region.
Whenever this happens, the BallRemover will remove the ball from the game (you will need to add a `removeFromGame(Game g)` method to Ball) and update the balls counter.

### What to do

Implement the strategy described above:

* Implement the `BallRemover`.
* Put a death-region block at (or below) the bottom of the screen, and make sure to register the BallRemover class as a listener of the death-region.
* Add a `Counter` member to Game to keep track of the number of available balls.
* Update the `run()` method of `Game` so that it will exit (`return`) when there are either no more blocks or no more balls.

Start a Game with 3 balls, and verify that the balls are indeed removed from the game when
they hit the death-region at the bottom of the screen, and that the game exits when all the
balls fall of the bottom of the screen.

```
An Opportunity
--------------
If you are adventurous and want your game to be even harder than it currently is,
you could create a special "killing block" that will sit among the regular blocks
and will remove balls that hit it.

With some more effort, you could also add a special kind of block that will introduce
a new ball whenever it is being hit.

You can do these things quite easily without changing the implementation of Block.
How?

(you are not required to actually implement this, but think of how you could implement
 it if we asked you to)
```

## Part 3 -- Keeping track of scores

We would like to be able to keep a score - the player should receive some points whenever
the ball hits a block. We will implement the following scoring rule: hitting a block is worth 5 points, and destroying a block is worth and additional 10 points. Clearning an entire level (destroying all blocks) is worth another 100 points.

### Keeping track of scores

We will add a Counter called score as a member of Game.

We will implement a HitListener called `ScoreTrackingListener` to update this counter when
blocks are being hit and removed.

```java
public class ScoreTrackingListener implements HitListener {
   private Counter currentScore;
   
   public ScoreTrackingListener(Counter scoreCounter) {
      this.currentScore = scoreCounter;
   }

   public void hitEvent(Block beingHit, Ball hitter) {
       ...
   }
}
```

**Remember to also add 100 points when all the blocks are removed** (this will happen outside of
the ScoreTrackingListener).

### Displaying the score

We would like to display the scores at the top of the screen, similar to the following screenshot:

![score](ass5/score.png)

Displaying a score is achieved by creating a sprite called `ScoreIndicator` which will be in charge of displaying the current score. The ScoreIndicator will hold a reference to the scores counter, and will be added to the game as a sprite positioned at the top of the screen.

Notice how value of the scores counter is updated by the ScoreTrackingListener and displayed by the ScoreIndicator, and that the ScoreIndicator doesn't even know that the ScoreTrackingListener exists, and vice versa.

Run a game and verify that the score is being displayed and updated as blocks are being hit and removed.

## Part 4 -- Multpile Lives

At this stage we will add support for "lives". Currently, the game ends whenever all the balls fall from the screen.  We want to change the behavior to the following:

* The game starts with k lives.
* When all the balls fall from the screen:
   * one life is lost
   * the paddle is created (if it doesn't exist yet) and moved to the center of the screen
   * a new ball (or several balls) are created
   * the game continues
* When the player has 0 lives, or when there are no more blocks, the game ends

This behavior will be implemented as follows:

* Add a number-of-lives counter to the Game.
* Create a `LivesIndicator` sprite that will sit at the top of the screen and indicate the number of lives.
* Rename the `run()` method of Game to `playOneTurn()`.
   * The `playOneTurn()` method should return when either there are no more balls or no more blocks (as it is currently doing).
   * Make sure that `playOneTurn()` starts by creating balls and putting the paddle at the bottom of the screen.
   * Note that `playOneTurn()` should not create new blocks, this should still happen in the initialize method.
* Create a new `run()` method that will:
   * call `playOneTurn()`.
   * Update the number of lives.
   * If there are more lives left, call `playOneTurn` again, else exit (`return`). 

Run a game with 4 lives and 2 balls in each life. Verify that lives decrease when all the balls fall from the screen, and that the game ends when all the lives are lost.

## Part 5: Deployment -- creating an executable .jar file.

We want the ability to distribute the game as a single self containing unit, so your goal is to create a _self-executing jar_ containing everything you need for the game (except the `biuoop-1.4.jar`).

This means that we should be able to run your game using the command:
```
java -jar ass5game.jar
```

Jar files are created using the `jar` command.  You can read about it here:

[Creating a JAR File](http://docs.oracle.com/javase/tutorial/deployment/jar/build.html)

[Modifying a Manifest File](http://docs.oracle.com/javase/tutorial/deployment/jar/modman.html)

You should create a new Makefile target called `jar` that will produce a jar file with the name `ass5game.jar`, containing all binaries and resources needed for the game to run.

We suggest that you begin by figuring out the command for producing a "regaular" jar file (not self executing).  That is, producing a jar file that can be run like this:

```
java -cp biuoop-1.4.jar:ass5game.jar Ass6Game
```
(notice how all the classes are inside the .jar files, but we tell the java command which class to run.)

At the next step you should make the jar self-executable (so that we don't need to specify which class to run, and that it will know by it self to load the `biuoop-1.4.jar`). we would like to just run:

```
java -jar ass5game.jar
```

To make the jar self-executable you will need to change the `META-INF/MANIFEST.MF` file generated inside the jar. You will need it to include the property `Main-Class`. This property will specify to the `JVM` what _Main Class_ to execute when using the `java -jar` command. We will also include a `Class-Path` property so that it would automatically know to load `biuoop-1.4.jar` (which will be located in the same directory). 

To add properties to the Manifest you will need to create a file `Mainfest.mf` with two lines:
```
Main-Class: Ass5Game
Class-Path: biuoop-1.4.jar
```

The `jar` command can be run with the `m` flag, to add properties to the Manifest from the another file, in our case we will use the `Mainfest.mf` we just created. 

If you get stuck, remember you can open the generated `.jar` file as if it was a `.zip` file. Seeing what was generated may help you understand better what you should change in your command. 

## What to submit

You need to submit a file called `ass5.zip` containing all the classes and interfaces described above.

Your `compile` target should compile all the classes.

Your single `run` target should run the main in the `Ass5Game` class (this class corresonds the `Ass3Game` class from assignment 3).

Your `jar` target should produce a file called `ass5game.jar` as specified in **Part 5**. We should be able to run your `.jar` file using the command:

```
java -jar ass5game.jar
```

The jar file should be created in the same directory as the makefile. To be clear, we should be able to use the following commands to run your code:
```
unzip ass5.zip
make compile
make jar
java -jar ass5game.jar
```
