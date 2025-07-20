These were the summary guides published to the Discord for programming lessons for the '25 season (conducted in late '24). They are here for reference, and, while still accurate, they don't reflect changes for lessons for the '26 season (older documents highlight different programming aspects and with a different order).

# Variables (posted 5/12/24)

Make a Java project in WPI Lib VSCode (Ctrl+Shift+P and type Java: create project, then choose no build system if I recall correctly) or use https://www.online-java.com/

The main difference for now between Python and Java is that in Python, the type of data is tied to the piece of data in a variable, and a variable can hold any type of data. In Java, the type is associated with the variable, and it must be set before the variable is used.

```python
a = 5
b = 6.3
c = "Hello"
d = True
```
 in Python becomes
```java
int a = 5;
double b = 6.3;
String c = "Hello";
boolean d = true;
 in Java.
```

You'll see some extra lines around a print statement in a Hello World program in Java; don't worry about these for now, but make sure that all of the code you do play with is inside these special lines. We'll go over those later.

You may declare a variable without using it such as `int var;`.  You also can set a variable again such as `b = 3.2;` without setting the type again.

`print("Hi")` in Python is `System.out.println("Hi");` in Java. Note that each statement ends in a semicolon.

```python
if var == 5:
  print("A")
elif var == 6:
  print("B")
else:
  print("C")
```
 in Python is
```java
if (var == 5) {
  System.out.println("A");
} else if (var == 6) {
  System.out.println("B");
} else {
  System.out.println("C");
}
```
 in Java. Note that instead of using indentation, Java encloses all of the statements inside `{` and `}`. If you only want one statement, it's optional... but it's a better practice to use them, anyways.

It has come up once, but `and`, `or`, and `not` in Python are `&&`, `||`, and `!` in Java.

# Loops and conditionals (posted 6/7/24)

## While Loops
While loops execute a block of code repeatedly as long as a condition holds true.

Python:
```python
counter = 0
while counter < 5:
    print(counter)
    counter = counter + 1
```

Java:
```java
int counter = 0;
while (counter < 5) {
    System.out.println(counter);
    counter = counter + 1;
}
```

## For Statements
Java offers two types of for loops: one that loops over the items in some collection (similar to Python’s for loops) and one that is move powerful and flexible but at the cost of being more complex.

Python:
```python
for i in range(5):
    print(i)
```

Java iterating over a collection:
```java
int[] numbers = {1, 2, 3, 4, 5};
for (int number : numbers) {
    System.out.println(number);
}
```

Java three-clause form:
```java
for (int i = 0; i < 5; i = i + 1) {
    System.out.println(i);
}
```

## Converting For Loops to While Loops
The three clauses are run 1. before the for loop to initialize it, 2. as a condition to see if the loop should run another time, and 3. immediately after the body of the loop before checking 2. again.

Java For Loop:
```java
for (int i = 0; i < 5; i = i + 1) {
    System.out.println(i);
}
```

Equivalent While Loop:
```java
int i = 0;
while (i < 5) {
    System.out.println(i);
    i = i + 1;
}
```

## Switch Statements
Java's switch is more structured for handling multiple conditions compared to Python’s if-elif-else.

Python:
```python
day = 2
if day == 1:
    print("Monday")
elif day == 2:
    print("Tuesday")
else:
    print("Other day")
```

Java:
```java
int day = 2;
switch (day) {
    case 1:
        System.out.println("Monday");
        break;
    case 2:
        System.out.println("Tuesday");
        break;
    default:
        System.out.println("Other day");
}
```

# Arrays (posted 6/7/24)
Java arrays are fixed in size and type once declared, unlike Python’s lists, but you can write an array of the same type but different size into the same variable.

Python:
```python
numbers = [1, 2, 3, 4, 5]
numbers[0] = 4
print(numbers[0]) # prints "4"
```

Java:
```java
int[] numbers = {1, 2, 3, 4, 5};
numbers[0] = 4
System.out.println(numbers[0]); // prints "4"
```

## Instantiating Empty Arrays
Python:
```python
empty_list = [None] * 5  # List of 5 'None' elements
```

Java:
```java
int[] emptyArray = new int[5];  // Array of 5 zeros
emptyArray = new int[2];        // You can set a variable to a new array of 
                                 // the same type but different size
```

## Finding Array Length
Python:
```python
numbers = [1, 2, 3, 4, 5]
print(len(numbers))  # Prints the length of the array
```

Java:
```java
int[] numbers = {1, 2, 3, 4, 5};
System.out.println(numbers.length);  // Prints the length of the array
```

## Java Documentation
[Java API documentation](https://docs.oracle.com/javase/8/docs/api/)
Often just Google it and look for the Oracle logo (A long “O” with a red background)

A sample problem if you want to play a bit with some of these:

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        
        System.out.print("Enter number of elements in the array: ");
        int n = scanner.nextInt();
        int[] numbers = new int[n];
        
        System.out.println("Enter " + n + " numbers:");
        for (int i = 0; i < n; i++) {
            numbers[i] = scanner.nextInt();
        }

        scanner.close();
        
        // Calculate sum, average, minimum, maximum, and how
        // many are above and below the average. Print these
        // with System.out.println
    }
}
```

# Lists (posted 6/19/24)
## ArrayLists vs Python Lists
In Python, you've used lists, which are flexible and can hold any type of object. Java has ArrayLists, which are similar but require you to specify the type of objects they can hold.

Python Example:
```python
numbers = [1, 2, 3]
numbers.append(4)  # Adding an element
numbers.insert(1, 5) # Insert at index 1
numbers.pop(2) # Remove at index 2
print(numbers)  # Output: [1, 5, 3, 4]
print(len(numbers)) # Output: 4
```

Java Example:
```java
import java.util.ArrayList;

ArrayList<Integer> numbers = new ArrayList<Integer>();
numbers.add(1);  // Adding an element
numbers.add(2);
numbers.add(3);
numbers.add(4);
numbers.add(1, 5);
numbers.remove(2);
System.out.println(numbers);  // Output: [1, 5, 3, 4]
System.out.println(numbers.size()); // Output: 4
```

## HashMaps vs Python Dictionaries
HashMaps in Java function like dictionaries in Python, mapping keys to values. However, just like ArrayLists, you need to declare the type of both keys and values in HashMaps.

Python Example:
```python
student_grades = {'Alice': 'A', 'Bob': 'B'}
student_grades['Charlie'] = 'C'  # Adding a new key-value pair
print(student_grades)  # Output: {'Alice': 'A', 'Bob': 'B', 'Charlie': 'C'}
print(len(student_grades)) # Output: 3
```

Java Example:
```java
import java.util.HashMap;

HashMap<String, String> studentGrades = new HashMap<String, String>();
studentGrades.put("Alice", "A");  // Adding a new key-value pair
studentGrades.put("Bob", "B");
studentGrades.put("Charlie", "C");
System.out.println(studentGrades);  // Output: {Alice=A, Bob=B, Charlie=C}
System.out.println(studentGrades.size()); // Output: 3
```

# Methods (posted 6/19/24)
## Introduction to Methods
A method is a named subunit of code that you can use and reuse in your program. This allows you to break your program into easier to understand parts and reuse code in different contexts. You can optionally pass one or more variables into the method to be used (called parameters, of course each with a type) and can return one piece of data (of a certain type, or void to return nothing).

Java Example:
```java
public static String greet(String name) {
    return "Hello " + name;
}

public static void main(String[] args) {
    System.out.println(greet("Alice"));  // Output: Hello Alice
}
```
# Methods and classes (posted 8/17/24)
Methods are named pieces of code that you can combine together. A method is able to take any number of inputs (including zero) called parameters that act like any other variable within the method. The method may just follow instructions within (it should be declared void), or it may return a variable of a particular type (declared before the method name) and returned with the return keyword. You may return at any point in a void method with just the `return` keyword.

```java
public void printHello() {
  System.out.println("Hello, world!");
  return;
}

public void move(int distance) {
  System.out.println("Moving " + distance + " meters forward.");
}

public int getBatteryLevel() {
  return batteryLevel;
}

public String greet(String name) {
  return "Hello, " + name + "!";
}
```

## Classes
Classes are “templates” to produce objects—bundles of related data (“fields”) along with behaviors that act on that data (methods). These are another way to organize your code and build composable units that are able to protect their state (it’s a lot easier to make sure the month of a date isn’t set to 14 if it can be written within only a few hundred lines of code rather than the entire program). 

Here we have a robot class. It has a combination of public and private fields and methods. 

```java
public class Robot {
  public int id;
  private int batteryLevel;
  private Robot friend;

  public void displayId() {
    System.out.println("Robot ID: " + id);
  }

  private void charge() {
    System.out.println("Charging...");
    batteryLevel = 100;
  }

  public void checkBattery() {
    this.charge();
    System.out.println("Battery level: " + batteryLevel);
  }

  public void setFriend(Robot friend) {
    this.friend = friend;
  }

  public void chargeFriend() {
    System.out.println("(applied to friend " + friend.id + ")");
    friend.charge();
  }

  public void displayFriendId() {
    this.friend.displayId();
  }
}
```

We can use this Robot class in code and interact with different objects. Each time you make a new robot from the Robot class, it is called an instance. Different instances have may have different data in them. But different variables can also refer to the same instance (more on this later)

```java
public class RobotDemo {
    public static void main(String[] args) {
        Robot robot1 = new Robot();
        Robot robot2 = new Robot();

        robot1.id = 1;
        robot2.id = 2;

        robot1.displayId(); // displays 1
        robot2.displayId(); // displays 2

        robot1.setFriend(robot2);
        robot1.chargeFriend();
        robot1.displayFriendId(); // displays 2

        Robot robot3 = robot1;
        robot3.displayId(); // displays 1 (it's the same robot as robot1)

        robot1.id = 4;
        robot3.displayId(); // displays 4 (it's still _the same robot_)

        robot1.batteryLevel = 50; // Error, private field
        robot1.charge(); // Error, private method
    }
}
```

# Values and references (posted 8/14/27)
Primitives (the basic types such as `int`, `bool`, or largely anything with a lowercase name) in Java are copied when using the equal sign or passing to methods. Each one is different and changing one won’t change another:
```java
public static void func(int x) {
    x = x + 1;
    System.out.println(x);
}

public static void main(String[] args) {
    int x = 5;
    int y = x;
    y = 6;
    func(y); // displays 7
    System.out.println(x); // displays 5
    System.out.println(y); // displays 6
}
```

But everything else is an “object”, an instance of a class. These tend to be bigger in memory and so the only thing that is copied around is an address to the object. These are called references.
```java
public static void func(Robot x) {
    x.id = x.id + 1;
    System.out.println(x.id);
}

public static void main(String[] args) {
    Robot robot1 = new Robot();
    robot1.id = 3;
    Robot robot2 = robot1;
    robot2.id = 4;
    func(robot2); // displays 5
    System.out.println(robot2.id); // displays 5
    System.out.println(robot1.id); // displays 5
}
```

# Method overloading (posted 8/17/24)
Multiple methods can have the same name as long as they have different sets of parameters. Both the name and arguments you use when calling a method determine which method is actually used.
```java
void move() {
  System.out.println("Moving forward.");
}

void move(int distance) {
  System.out.println("Moving " + distance + " meters forward.");
}
```

*Be careful!—some data types can automatically convert, like float to double*

# Inheritance, abstract classes, and interfaces (posted 11/17/24)
## Inheritance
Inheritance allows one class to "inherit” fields and methods from a parent which allows for multiple variations of code to work the same in code that uses it. The extends keyword is used to indicate that one class is derived from another.
```java
public class Animal {
  public void eat() {
    System.out.println("This animal eats food.");
  }

  public void sleep() {
    System.out.println("This animal sleeps.");
  }
}

public class Dog extends Animal {
  public void sleep() {
    System.out.println("This dog sleeps.");
  }

  public void bark() {
    System.out.println("This dog barks.");
  }
}
```

In the example above, `Dog` inherits the eat and sleep methods from `Animal`, but only `Dog` has the `bark` method. Both `Animal` and `Dog` have their own versions of `sleep`.
```java
Animal a = new Animal();
Animal da = new Dog();

Dog d = new Dog();

a.eat(); // Calls `Animal`'s implementation of `eat`
a.sleep(); // Calls `Animals`'s implementation of `sleep`

da.eat(); // Calls `Animal`'s implementation of `eat`
a.sleep(); // Calls `Dogs`'s implementation of `sleep` (it's a `Dog` even though it's in an `Animal` type variable)
da.bark(); // THIS WILL NOT COMPILE!!! We put a `Dog` in a variable that holds an `Animal`.

d.eat(); // Calls `Animal`'s implementation of `eat`
a.sleep(); // Calls `Dogs`'s implementation of `sleep`
d.bark(); // Calls `Dog`'s implementation of `eat`
```

## Abstract Classes
An abstract class cannot be instantiated on its own but instead must be inherited by other classes. It can be used for making classes that don’t make sense on their own but allow for other classes to fill in details. Abstract classes include abstract methods that do not specify a body. The implementing class must provide the body of these methods.
```java
public abstract class Machine {
  public abstract void start();
  public void stop() {
    System.out.println("Machine stopping.");
  }
}

public class Car extends Machine {
  public void start() {
    System.out.println("Car starting.");
  }
}
```

Here we can make a variable of type `Machine`, but we cannot create an instance via `new`. We can only make a `Car` instance.

## Interfaces
An interface is similar to a class but it can contain only constants, method signatures, and default methods implementations that can be used if not overridden by a class. Interfaces cannot contain fields. The methods in interfaces are abstract by default and don’t need the `abstract` keyword.
```java
public interface Flyable {
  void fly();
}

public class Bird implements Flyable {
  public void fly() {
    System.out.println("Bird flying.");
  }
}

public class Airplane implements Flyable {
  public void fly() {
    System.out.println("Airplane flying.");
  }
}
```

Interfaces allow classes to have certain behaviors that can be used where it wouldn’t make sense to use the a class’s parents (here a bird and airplane both fly but otherwise are two very different things that work in completely different ways).