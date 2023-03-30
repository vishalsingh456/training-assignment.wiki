# Java Fundamentals

## Declarations and Access Controls
In Java, a class is a blueprint or template for creating objects that have a specific set of  attributes (instance variables) and behaviors (methods). Classes define the properties and behaviors of objects that will be created based on them. This is a class declaration. The class body (the area between the braces) contains all the code that provides for the life cycle of the objects created from the class, constructors for initializing new objects, declarations for the fields that provide the state of the class and its objects, and methods to implement the behavior of the class and its objects.
```
[access modifier] class ClassName {
    // class variables
    // constructors
    // methods
}
```
Access control in Java refers to the ability to restrict access to classes, methods, and variables in a program. Java provides four access modifiers that can be used to control the visibility of classes, methods, and variables:

1. `Public`: Public classes, methods, and variables can be accessed from any class in any package.
1. `Private`: Private classes, methods, and variables can only be accessed within the same class. They are not visible outside the class.
1. `Protected`: Protected methods and variables can only be accessed within the same class, or by subclasses in the same package or in a different package. Protected classes are not allowed in Java.
1. `Default (no modifier)`: Classes, methods, and variables with no access modifier (also known as package-private) can only be accessed within the same package. They are not visible outside the package.

_In addition to the access modifiers, Java also has access specifiers that can be used to control access to different parts of a program. These include `final`, `static`, `abstract`, and `synchronized`._

## Declare Classes

In object-oriented programming, a class is a blueprint or template for creating objects that share similar properties and behavior. A class is essentially a user-defined data type that encapsulates data and methods (functions) that operate on that data. 

In Java, a class declaration begins with the class keyword, followed by the class name, and then the class body enclosed in curly braces. The class body contains the fields (variables) and methods that define the class's behavior.

```
public class Person {
    // Fields (instance variables)
    private String name;
    private int age;

    // Constructor
    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    // Methods
    public void setName(String name) {
        this.name = name;
    }

    public void setAge(int age) {
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }
}
```

In this example, we've declared a `Person` class that has two fields (`name` and `age`) and four methods (`setName()`, `setAge()`, `getName()`, and `getAge()`). The `setName()` and `setAge()` methods are used to set the name and age fields, respectively. The `getName()` and `getAge()` methods are used to retrieve the name and age fields, respectively.

## Declare Interfaces
In Java, an interface is a collection of method signatures (with no implementation) that define a set of behaviors that a class can implement. Any class that implements an interface must implement all of its methods. Interfaces are declared using the `interface` keyword, and can contain only method signatures, default methods, and static methods (but not instance variables). 

Here is an example of an interface declaration:

```
public interface MyInterface {
   public void method1();
   public void method2();
}
```

To implement an interface, a class uses the `implements` keyword and provides an implementation for each method in the interface :

```
public class MyClass implements MyInterface {
   public void method1() {
      // implementation for method1
   }

   public void method2() {
      // implementation for method2
   }
}
```
### Why do need the Interfaces?

1. **To achieve abstraction** : Interfaces allow you to separate the specification of a class from its implementation. By defining an interface, you can hide the details of a class and only expose its essential features.

1. **To define a contract between components** : Interfaces can be used to define a contract between different components of a system. By specifying an interface, you can define the expected behavior of a component and ensure that any class that implements that interface conforms to that behavior.

1. **To provide a common language for communication** : Interfaces can be used as a common language between different parts of a system. By agreeing on an interface, different parts of a system can communicate with each other and share information in a standardized way.

1. **To enable multiple inheritance** : Java does not allow multiple inheritance of classes, but it does allow a class to implement multiple interfaces. This can be useful when you want to combine the behavior of multiple classes in a single class

## Declare Class Members

In Java, you can declare the following types of class members:

1. **Fields** : Fields are variables that are associated with an instance of a class. They can be either instance variables (also called non-static variables) or class variables (also called static variables).
```
public class MyClass {
    // instance variable
    private int num;

    // class variable
    public static String name = "ThanosWasRight";
}
```


2. **Constructors** : Constructors are special methods that are used to create objects of a class. They have the same name as the class and can take parameters.
```
public class MyClass {
    // constructor with no parameters
    public MyClass() {
        // initialization code here
    }

    // constructor with parameters
    public MyClass(int num) {
        // initialization code here
    }
}
```


3. **Methods** : Methods are functions that are associated with a class. They can be either instance methods (also called non-static methods) or class methods (also called static methods).
```
public class MyClass {
    // instance method
    public void doSomething() {
        // method code here
    }

    // class method
    public static void printName() {
        System.out.println("MyClass");
    }
}
```

4. **Inner classes** : Inner classes are classes that are defined inside another class. They can be either static or non-static.
```
public class MyClass {
    // non-static inner class
    public class InnerClass {
        // inner class code here
    }

    // static inner class
    public static class StaticInnerClass {
        // static inner class code here
    }
}
```
**The main difference between an inner class and a static inner class is the way they are associated with the outer class:**
1. `Inner classes` are associated with an instance of the outer class. This means that you can only create an instance of an inner class if you have an instance of the outer class to associate it with.
2. `Static inner classes` are not associated with any instance of the outer class. This means that you can create an instance of a static inner class without having an instance of the outer class.

_Another difference between inner classes and static inner classes is that inner classes can access the fields and methods of the outer class (even if they are private), while static inner classes cannot. However, static inner classes can access the static fields and methods of the outer class._



## Constructors
Constructors in Java are special methods that are used to create objects of a class. They have the same name as the class and can take parameters. Constructors are called automatically when an object of a class is created using the new keyword. They are responsible for initializing the instance variables of the object with default or specified values. 

There are two types of constructors in Java:
1. **Default constructor**: This is a constructor that takes no parameters. If you do not provide any constructors in your class, Java automatically creates a default constructor for you. The default constructor initializes all instance variables of the object with default values. 

2. **Parameterized constructor**: This is a constructor that takes one or more parameters. It allows you to pass values to the constructor and initialize the instance variables of the object with those values.

_Here is an example of a class with both a default constructor and a parameterized constructor_
```
public class MyClass {
    private int num;
    private String name;

    // default constructor
    public MyClass() {
        num = 0;
        name = "default";
    }

    // parameterized constructor
    public MyClass(int num, String name) {
        this.num = num;
        this.name = name;
    }
}
```
When you create an object of the MyClass class, you can use either the default constructor or the parameterized constructor, depending on whether you want to initialize the instance variables with specific values or with their default values. 

_Here is an example_
```
// create an object using the default constructor
MyClass obj1 = new MyClass();

// create an object using the parameterized constructor
MyClass obj2 = new MyClass(10, "John");
```

## Destructors
* Java does not have destructors in the same sense as some other programming languages like C++. In Java, there is no explicit destructor method that you can define in a class. Instead, Java has a garbage collector that automatically manages memory allocation and deallocation for objects.

* When an object is no longer being referenced by any part of a Java program, the garbage collector will automatically free up the memory occupied by that object. This means that there is no need for an explicit destructor method to deallocate memory for objects in Java.

* In Java, objects are created dynamically on the heap and are automatically garbage collected when they are no longer in use. The garbage collector determines when an object is no longer in use by checking if it is referenced by any other objects in the program. If there are no references to an object, it becomes eligible for garbage collection.

## Access Modifiers (Public, Private, Protected)
Access modifiers in Java are keywords that are used to control the visibility and accessibility of classes, methods, and variables. They help to enforce encapsulation and ensure that the implementation details of a class are not exposed to the outside world. There are four access modifiers in Java:

1. `public`: The public access modifier allows classes, methods, and variables to be accessed from anywhere in the program. This means that they can be accessed by other classes in the same package or in different packages. Here is an example:
```
public class Example {
    public int number;

    public void publicMethod() {
        // method implementation
    }
}
```

2. `private`: The private access modifier restricts access to the class, method, or variable to only within the same class. This means that other classes in the same package or in different packages cannot access the private member directly. Here is an example:
```
public class Example {
    private int number;

    private void privateMethod() {
        // method implementation
    }
}
```

3. `protected`: The protected access modifier allows access to the class, method, or variable within the same class, subclasses, and other classes in the same package. However, it restricts access to classes in different packages that are not subclasses of the class. Here is an example:
```
public class Example {
    protected int number;

    protected void protectedMethod() {
        // method implementation
    }
}
```

4. `default` : If no access modifier is specified, then the member has package-private access. This means that the member can be accessed within the same package, but not by classes in other packages. Here is an example:
```
public class Example {
    int number;

    void defaultMethod() {
        // method implementation
    }
}
```

## Initialization Blocks
In Java, Initialization Blocks are code blocks that are executed when an instance of a class is created or when a class is loaded. There are two types of Initialization Blocks in Java: Static Initialization Blocks and Instance Initialization Blocks.
1. **Static Initialization Blocks** : Static Initialization Blocks are executed when a class is loaded into memory, and they are used to initialize static variables or perform any other static initialization tasks. The syntax for a static initialization block is as follows:
```
public class Example {
    static int number;
    static {
        // static initialization block
        number = 10;
    }
}
```

2. **Instance Initialization Blocks** : Instance Initialization Blocks are executed when an instance of a class is created, and they are used to initialize instance variables or perform any other instance initialization tasks. The syntax for an instance initialization block is as follows:
```
public class Example {
    int number;
    {
        // instance initialization block
        number = 10;
    }
}
```
#### Note : 
* It is important to note that Initialization Blocks are executed in the order in which they appear in the code. If a class has both static and instance initialization blocks, then the static initialization block is executed first, followed by the instance initialization block for each instance of the class. 

* Additionally, it is important to understand that Initialization Blocks are not the same as Constructors in Java. Constructors are used to initialize objects and can take arguments, whereas Initialization Blocks are used to initialize variables and cannot take arguments.

## Arrays
In Java, an array is a collection of similar type of elements that are stored in contiguous memory locations. Arrays can be used to store a fixed number of elements of a specific type, and they can be accessed by index values. Arrays in Java are a powerful and flexible tool for storing and manipulating collections of similar type of data. They are commonly used in programming to store and process large amounts of data efficiently.

Here's an example of how to declare and initialize an array in Java:
```
int[] numbers = { 1, 2, 3, 4, 5 };
```
We can also declare an array without initializing it, and then initialize it later:
```
int[] numbers = new int[5];
numbers[0] = 1;
numbers[1] = 2;
numbers[2] = 3;
numbers[3] = 4;
numbers[4] = 5;
```
* An array can be of any data type, such as `int`, `float`, `double`, `char`, `boolean`, or even `objects`.

Arrays can also be used to create multi-dimensional arrays, which are arrays of arrays. For example, a 2-dimensional array can be declared and initialized as follows:
```
int[][] matrix = { {1, 2}, {3, 4}, {5, 6} };
```

## Enums
In Java, an `enum` (short for enumeration) is a special type of class that represents a group of related constants. Enums are used to define a fixed set of values that can be used in a program, and they provide type-safety and readability to the code. In this example, we have defined an enum called DayOfWeek that represents the seven days of the week as constants. By convention, enum constants are usually written in uppercase letters. 


Here is an example of how to define an enum in Java:
```
public enum DayOfWeek {
    MONDAY,
    TUESDAY,
    WEDNESDAY,
    THURSDAY,
    FRIDAY,
    SATURDAY,
    SUNDAY
}
```

We can use an enum in a program like this:
```
DayOfWeek day = DayOfWeek.MONDAY;
if (day == DayOfWeek.SATURDAY || day == DayOfWeek.SUNDAY) {
    System.out.println("It's the weekend!");
} else {
    System.out.println("It's a weekday.");
}
```
* Because we are using an enum, the code is more readable and type-safe than if we were using strings or integers to represent the days of the week.

## Naming Conventions
In Java, there are certain naming conventions that are commonly used to make the code more readable and maintainable. These conventions are not enforced by the language itself, but they are widely adopted by the Java community and are considered best practices. Here are some of the most important naming conventions in Java: 

1. **Class names** should be in CamelCase and start with a capital letter. For example: MyClass, CustomerAccount, Person.

2. **Interface names** should also be in CamelCase and start with a capital letter. Additionally, they should be prefixed with the letter 'I'. For example: IMyInterface, ICalculator, IListener.

3. **Method names** should be in camelCase and start with a lowercase letter. For example: calculateTotal(), printDetails(), getName().

4. **Variable names** should also be in camelCase and start with a lowercase letter. For example: firstName, totalAmount, isComplete.

5. **Package names** should be in lowercase letters and should be a single word or a series of words separated by periods. For example: com.example.myproject, org.apache.commons.lang3.

6. **Parameter/Fields names** should be in camelCase and start with a lowercase letter. For example: name, age, amount.

***

# OOPs
Object-oriented programming (OOP) is a programming paradigm that is based on the concept of objects. In Java, OOP is implemented through classes, which are templates for creating objects.
## Encapsulation
* Encapsulation is one of the four fundamental principles of object-oriented programming (OOP) and refers to the mechanism of hiding the internal workings of an object from the outside world and exposing only the necessary information to interact with it.

* In OOP, an object is an instance of a class that has its own set of attributes (data) and methods (functions). Encapsulation allows the data of an object to be protected from unwanted access and modification by outside code.

* To achieve encapsulation, the internal data of an object is declared as private or protected and can only be accessed through the public methods of the object. The public methods act as a gateway to the internal state of the object and can provide access to or modify the object's data in a controlled manner. This helps to ensure that the object's internal state remains consistent and avoids accidental or intentional interference from other code.

Here is an example : 
```
public class BankAccount {
    private int accountNumber;
    private double balance;
    
    public void setAccountNumber(int accountNumber) {
        this.accountNumber = accountNumber;
    }
    
    public int getAccountNumber() {
        return accountNumber;
    }
    
    public void setBalance(double balance) {
        this.balance = balance;
    }
    
    public double getBalance() {
        return balance;
    }
}
```

## Inheritance
* Inheritance is one of the four fundamental principles of object-oriented programming (OOP) and refers to the ability of a class to inherit properties and methods from another class. The class that is inherited from is known as the superclass or parent class, and the class that inherits from it is known as the subclass or child class.

* Inheritance allows the subclass to reuse the code and functionality of the parent class, thus promoting code reusability and reducing code redundancy. The subclass can also add new methods or properties or override existing ones inherited from the parent class, allowing for further customization and specialization.

* To implement inheritance in OOP, the parent class is defined with its properties and methods, and the child class is defined with the keyword "extends" followed by the name of the parent class. The child class then has access to all the properties and methods of the parent class.
```
public class Rectangle {
    private double length;
    private double width;
    
    public Rectangle(double length, double width) {
        this.length = length;
        this.width = width;
    }
    
    public double getLength() {
        return length;
    }
    
    public void setLength(double length) {
        this.length = length;
    }
    
    public double getWidth() {
        return width;
    }
    
    public void setWidth(double width) {
        this.width = width;
    }
    
    public double getArea() {
        return length * width;
    }
}

public class Box extends Rectangle {
    private double height;
    
    public Box(double length, double width, double height) {
        super(length, width);
        this.height = height;
    }
    
    public double getHeight() {
        return height;
    }
    
    public void setHeight(double height) {
        this.height = height;
    }
    
    public double getVolume() {
        return getArea() * height;
    }
}
```

```
Rectangle rectangle = new Rectangle(10, 5);
System.out.println("Rectangle area: " + rectangle.getArea());

Box box = new Box(10, 5, 2);
System.out.println("Box volume: " + box.getVolume());
```
## Polymorphism
* Polymorphism is one of the fundamental principles of object-oriented programming (OOP) that refers to the ability of objects to take on multiple forms or behaviors based on their context. It allows objects to be used in a variety of ways without knowing their specific type or implementation.

* Polymorphism allows code to be written in a more flexible and extensible manner, as objects can be used in a variety of contexts without needing to know their specific implementation. This also allows for greater code reuse and easier maintenance, as changes to a single implementation of a method can be propagated to all classes that use that method.

* A person at the same time can have different characteristics. Like a man at the same time is a father, a husband, and an employee. So the same person possesses different behavior in different situations. 

### Types of Polymorphism : 
1. `Compile-time polymorphism or method overloading` :
This type of polymorphism is resolved at compile-time and is also known as static polymorphism. Method overloading is an example of compile-time polymorphism, where multiple methods can have the same name, but their parameters are different. The appropriate method to call is determined at compile-time based on the arguments passed to the method. 

Here is an example:
```
class Math {
   public int add(int a, int b) {
      return a + b;
   }

   public double add(double a, double b) {
      return a + b;
   }
}
```

2. `Runtime polymorphism or method overriding`:
This type of polymorphism is resolved at runtime and is also known as dynamic polymorphism. Method overriding is an example of runtime polymorphism, where a method in a subclass has the same name and signature as a method in its parent class. When the method is called on an object of the subclass, the method in the subclass is called instead of the method in the parent class. 
```
class Animal {
   public void speak() {
      System.out.println("The animal makes a sound");
   }
}

class Dog extends Animal {
   public void speak() {
      System.out.println("The dog barks");
   }
}
```
_Here, the method "speak" is overridden in the "Dog" class, and when the method is called on an object of the "Dog" class, the "speak" method in the "Dog" class is called instead of the method in the parent "Animal" class._

 
## Overriding
* Method overriding is a feature in object-oriented programming that allows a subclass to provide its own implementation of a method that is already defined in its superclass. When a subclass overrides a method, it provides a new implementation of the method that is specific to the subclass, while keeping the same method signature as the original method. 

* When an object of the subclass type is used to invoke the overridden method, the subclass's implementation of the method is executed instead of the superclass's implementation. This allows the subclass to modify the behavior of the method inherited from the superclass without changing the interface of the class.

Here's an example that demonstrates method overriding in Java:
```
class Animal {
   public void makeSound() {
      System.out.println("The animal makes a sound");
   }
}
class Dog extends Animal {
   public void makeSound() {
      System.out.println("The dog barks");
   }
}
public class Main {
   public static void main(String[] args) {
      Animal myAnimal = new Animal();
      Animal myDog = new Dog();
      myAnimal.makeSound();
      myDog.makeSound();
   }
}
```

Output : 
```
The animal makes a sound
The dog barks
```
_This demonstrates how method overriding works in Java. When a method is called on an object, Java looks for the method in the object's class first. If the method is not found, it looks in the superclass, and so on up the inheritance chain. If the method is found in a subclass, the subclass's implementation is called instead of the superclass's implementation._


## Overloading
* Method overloading is a feature in object-oriented programming that allows a class to have multiple methods with the same name, but with different parameters. When a method is called, Java determines which version of the method to call based on the number, type, and order of the parameters passed to the method.

* Method overloading allows us to write code that can handle different types of input without having to write separate methods with different names. This makes the code more concise and easier to read. It also provides more flexibility to the code by allowing the method to operate on different types of input without the need for multiple methods.

* When overloading a method, the method name must be the same, but the parameter list must be different. The parameter list can differ in the number of parameters, their types, or their order. The return type of the method is not considered as part of the method signature, _so two methods with the same name and parameter list but different return types are not considered to be overloaded, and will result in a compilation error_.

Here's an example that demonstrates method overloading in Java:
```
class Calculator {
   public int add(int x, int y) {
      return x + y;
   }
   public double add(double x, double y) {
      return x + y;
   }
   public int add(int x, int y, int z) {
      return x + y + z;
   }
}
public class Main {
   public static void main(String[] args) {
      Calculator calc = new Calculator();
      System.out.println(calc.add(5, 10));
      System.out.println(calc.add(5.5, 10.5));
      System.out.println(calc.add(5, 10, 15));
   }
}
```
Output:
```
15
16.0
30
```


***


# Operators
In Java, operators are symbols or keywords that are used to perform specific operations on operands, which can be variables, literals, or expressions. Java supports a wide variety of operators, including arithmetic operators, relational operators, logical operators, bitwise operators, assignment operators, and conditional operators.

## Instanceof
In Java, the `instanceof` operator is used to test whether an object is an instance of a particular class or interface. The `instanceof` operator returns a boolean value, true if the object is an instance of the specified class or interface, and false otherwise.


The syntax of the instanceof operator is as follows:
```
object instanceof class
```

Here's an example of how the instanceof operator can be used:
```
public class Example {
    public static void main(String[] args) {
        Object obj1 = new String("Hello");
        Object obj2 = new Integer(42);

        System.out.println(obj1 instanceof String);   // true
        System.out.println(obj1 instanceof Object);   // true
        System.out.println(obj2 instanceof Integer);  // true
        System.out.println(obj2 instanceof Object);   // true
        System.out.println(obj1 instanceof Integer);  // false
        System.out.println(obj2 instanceof String);   // false
    }
}
```

## Conditional
In Java, the conditional operator (also known as the ternary operator) is a shorthand way of writing an if-else statement. The conditional operator takes three operands: a boolean expression, an expression to be evaluated if the boolean expression is true, and an expression to be evaluated if the boolean expression is false. The conditional operator can be a useful way to write concise and readable code when dealing with simple if-else statements.


The syntax of the conditional operator is as follows:
```
boolean_expression ? expression_if_true : expression_if_false
```

## Logical
In Java, logical operators are used to combine boolean expressions and produce a new boolean value. Java provides three logical operators: && (logical AND), || (logical OR), and ! (logical NOT). Logical operators are an important part of conditional statements and loops in Java, and are used extensively in boolean expressions in Java programs.


1. `&& (logical AND)`: The && operator returns true if both of its operands are true, and false otherwise. If the first operand is false, the second operand is not evaluated, since the overall result will always be false.

2. `|| (logical OR)`: The || operator returns true if at least one of its operands is true, and false otherwise. If the first operand is true, the second operand is not evaluated, since the overall result will always be true.

3. `! (logical NOT)`: The ! operator is a unary operator that negates the boolean value of its operand. If the operand is true, the ! operator returns false, and if the operand is false, the ! operator returns true.


## Arithmetic
In Java, arithmetic operators are used to perform basic arithmetic operations on numerical data types. Arithmetic operators are an essential part of performing mathematical calculations in Java programs. Java provides the following arithmetic operators:

1. `+ (addition)`: Adds two operands and produces the sum. Also used for string concatenation.

2. `- (subtraction)`: Subtracts the second operand from the first operand and produces the difference.

3. `* (multiplication)`: Multiplies two operands and produces the product.

4. `/ (division)`: Divides the first operand by the second operand and produces the quotient.

5. `% (modulus)`: Divides the first operand by the second operand and produces the remainder.


***

# Control Flow Statements
## For Loop
In Java, a for loop is a control flow statement that allows you to execute a block of code repeatedly a certain number of times, or for a specified range of values. The syntax for a for loop in Java is as follows:
```
for (initialization; condition; update) {
    // code to be executed
}
```
* for loops are an essential part of Java programming and are used to iterate over arrays, lists, and other data structures, as well as to execute a block of code a specific number of times.

## Enhanced For Loop
The enhanced for loop (also known as the "for-each" loop) is a simpler way of iterating through an array or a collection of elements in Java. It was introduced in Java 5 and provides a more concise and readable way of looping through elements compared to a traditional for loop. The syntax of an enhanced for loop is as follows:
```
for (elementType element : array) {
    // code to be executed
}
```
* The enhanced for loop can also be used to iterate through collections such as lists and sets in Java. It's a useful tool for quickly and easily iterating through collections of elements in your Java programs.

## While Loop
In Java, a while loop is a control flow statement that allows you to execute a block of code repeatedly as long as a certain condition is true. The while loop consists of a single condition that is evaluated before each iteration of the loop. If the condition is true, the loop body is executed; otherwise, the loop terminates.The syntax for a while loop in Java is as follows:
```
while (condition) {
    // code to be executed
}
```

## Switch
In Java, the switch statement provides a convenient way to execute different blocks of code based on the value of a variable or an expression. It is often used as a replacement for a series of if-else statements when you have a large number of possible conditions to check. 

The syntax for a switch statement in Java is as follows:

```
switch (expression) {
    case value1:
        // code to be executed if expression == value1
        break;
    case value2:
        // code to be executed if expression == value2
        break;
    // add more cases as needed
    default:
        // code to be executed if none of the cases match
        break;
}
```
* Here, expression is the variable or expression that you want to test against different values. Each case specifies a possible value that expression can take, along with the code to be executed if the value matches the case. The default case specifies the code to be executed if none of the cases match the value of expression. The break statement is used to exit the switch block and prevent execution of the subsequent cases.

## Do Loop
In Java, a loop is a control structure that allows you to execute a block of code repeatedly based on a condition. One type of loop in Java is the "do-while" loop. In this syntax, the code within the curly braces {} is executed at least once, and then the condition is checked. 

If the condition is true, the loop will continue to execute and the code within the curly braces will be executed again. If the condition is false, the loop will end and the code execution will continue after the loop. 

The syntax of a do-while loop in Java is as follows:
```
do {
    // code to be executed
} while (condition);
```

## Continue
In Java, the continue keyword is used within loops (such as for, while, or do-while loops) to skip the rest of the code within the loop for the current iteration, and move on to the next iteration.

## Break
* In Java, the break keyword is used within loops (such as for, while, or do-while loops) and switch statements to immediately exit the loop or switch block.
* Similarly, the break keyword can be used within a switch statement to exit the switch block. When break is encountered in a switch block, the execution of the block is immediately exited and the code execution continues after the switch block.

## Labelled/Unlabelled Statements
1. In Java, a labeled statement is a statement that is preceded by a label (an identifier followed by a colon :). A labeled statement can be used in conjunction with the break and continue keywords to control the flow of execution in nested loops and switch statements.

Here's an example of a labeled statement in Java:
```
outerloop:
for (int i = 1; i <= 5; i++) {
    innerloop:
    for (int j = 1; j <= 3; j++) {
        if (i * j > 4) {
            break outerloop; // exit both loops
        }
        System.out.println(i + " " + j);
    }
}
```
2.  An unlabeled statement is a statement that is not preceded by a label. These statements can be used within loops and switch statements to control the flow of execution.

Here's an example of an unlabeled continue statement in Java:
```
for (int i = 1; i <= 10; i++) {
    if (i % 2 == 0) {
        continue; // skip even numbers
    }
    System.out.println(i);
}
```

***

# Exceptions
In Java, an exception is an event that occurs during the execution of a program that disrupts the normal flow of the program's instructions. When an exception occurs, the program stops executing its normal instructions and instead jumps to a special block of code called an exception handler. Exceptions can be thrown manually by a program, or they can be thrown automatically by the Java Virtual Machine (JVM) when it encounters an error.

There are two types of exceptions in Java: checked exceptions and unchecked exceptions. 
* Checked exceptions must be handled explicitly by the programmer in their code, either by catching the exception or by declaring that the method throws the exception. 
* Unchecked exceptions, on the other hand, do not need to be handled explicitly, and can be caught or allowed to propagate up the call stack.

An exception can be caused by a variety of factors, such as: 
1. Division by zero
2. Null pointer dereference
3. Out of bounds array access
4. Invalid input data
5. Invalid format
6. File or I/O errors
7. Network errors

## Try-Catch
The try statement allows you to define a block of code to be tested for errors while it is being executed.

The catch statement allows you to define a block of code to be executed if an error occurs in the try block.

* The try-and-catch keywords come in pairs 
Here's the basic syntax of a try-catch statement in Java:
```
try {
    // code that might throw an exception
} catch (ExceptionType1 e1) {
    // code to handle ExceptionType1
} catch (ExceptionType2 e2) {
    // code to handle ExceptionType2
} 
```

## Try-with-Resource
In Java, the try-with-resources statement is used to automatically close resources that are opened in a try block, even if an exception is thrown. Prior to Java 7, it was necessary to use a finally block to close resources, but the try-with-resources statement simplifies this process. In this syntax, one or more resources are declared and initialized in the try block. These resources are automatically closed at the end of the try block, even if an exception is thrown. 

Here's the basic syntax of a try-with-resources statement in Java:
```
try (ResourceType resource1 = new ResourceType();
     ResourceType resource2 = new ResourceType();) {
    // use resources
} catch (Exception e) {
    // handle exceptions
}
```

Here's an example of a try-with-resources statement in Java:
```
try (FileWriter writer = new FileWriter("output.txt")) {
    writer.write("Hello, world!");
} catch (IOException e) {
    System.out.println("An error occurred: " + e.getMessage());
}
```
* In this example, a FileWriter is declared and initialized in the try block. The write method is called to write a string to the file. Because the FileWriter was declared in the try block, it is automatically closed when the try block is exited, regardless of whether an exception was thrown.


## Finally
The finally block is optional and is used to specify code that should be executed regardless of whether an exception was thrown or not. This block is typically used to clean up resources or perform final operations. 
```
try {
    // code that might throw an exception
} catch (ExceptionType1 e1) {
    // code to handle ExceptionType1
} catch (ExceptionType2 e2) {
    // code to handle ExceptionType2
} finally {
    // code to be executed regardless of whether an exception was thrown or not
}
```
* In this syntax, the try block encloses the code that might throw an exception. If an exception is thrown, the corresponding catch block is executed. The catch block specifies the type of exception it can handle, and the variable is used to reference the exception object.

The finally block is used to specify code that should be executed regardless of whether an exception was thrown or not. This block is executed after the try block and the catch block, and it can be used to close resources or perform other final operations.


## Exception Hierarchy
In Java, exceptions are organized into a hierarchy of classes and subclasses. The root of the hierarchy is the Throwable class, which has two main subclasses: Error and Exception.

![01](https://user-images.githubusercontent.com/93374839/221535271-782e659e-b019-49ed-945e-0c3ef4b00e82.png)

`Error` objects are thrown to indicate serious problems that cannot be handled by the program, such as OutOfMemoryError or StackOverflowError. These errors are typically caused by problems outside of the program's control, such as hardware failures or operating system problems.

`Exception` objects, on the other hand, are thrown to indicate problems that can be handled by the program. There are several subclasses of Exception, including RuntimeException and IOException.

![01](https://user-images.githubusercontent.com/93374839/221536031-295bfb2a-fcf3-4155-a21b-becd71ec09a7.png)

* Checked Exceptions: Checked exceptions are called compile-time exceptions because these exceptions are checked at compile-time by the compiler.

* Unchecked Exceptions: The unchecked exceptions are just opposite to the checked exceptions. The compiler will not check these exceptions at compile time. In simple words, if a program throws an unchecked exception, and even if we didn’t handle or declare it, the program would not give a compilation error.

## Creating a custom Exception
Creating our own Exception is known as custom exception or user-defined exception. Basically, Java custom exceptions are used to customize the exception according to user need. Here are some reasons why you might want to use custom exceptions in your code:

1. **Better readability**: Custom exceptions can provide better readability to your code by describing the error in a more meaningful way. 

2. **Custom error handling**: Custom exceptions can be used to handle specific errors in a unique way. Custom exceptions can be tailored to meet these specific needs.

3. **Encapsulation**: Custom exceptions allow you to encapsulate the error-handling logic in one place. 

Here's an example of how to create a custom exception class: 
```
class NegativeNumberException extends RuntimeException 
{
    NegativeNumberException(String message) 
    {
        super(message);
    }
};
class AAA
{
    public int square(int num) throws NegativeNumberException 
    {
        if(num<0) throw new NegativeNumberException("Things just got out of hands...");
        return num*num;
    }
};
class eg1psp
{
    public static void main(String gg[])
    {
        try 
        {
            AAA a=new AAA();
            int result=a.square(-4);
            System.out.println(result);
        }catch(NegativeNumberException e) 
        {
        System.out.println("An error occurred   : " + e.getMessage());
        }
    }
};
```

* In this example, a new exception class called NegativeNumberException is created by extending the Exception class. The constructor for this class calls the constructor of the Exception class and passes it a message that will be displayed when the exception is thrown.
* To use the custom exception, you can throw it from a method using the throw keyword.
* In this example, the square method is called with a negative number as input. This causes a NegativeNumberException to be thrown, which is caught by a catch block in the main method. The getMessage method of the NegativeNumberException class is used to display an error message to the user.


***

# Strings
## String, StringBuilder and StringBuffer.
### Strings
In Java, a string is a sequence of characters. Strings are a fundamental data type and are widely used in programming. Strings in Java are represented by the String class, which is part of the Java API. 

Here are some important features of strings in Java:

1. **Strings are immutable**: Once a string is created, it cannot be changed. Any operation that modifies a string actually creates a new string.
2. **String literals**: String literals are created using double quotes. For example, "Hello, world!" is a string literal.
3. **String concatenation**: Strings can be concatenated using the + operator. For example, "Hello, " + "world!" creates a new string that contains the concatenation of the two original strings.
4. **String methods**: The String class provides many useful methods for manipulating strings. Some common methods include length(), charAt(), substring(), indexOf(), toLowerCase(), toUpperCase(), trim(), and split().
5. **String comparison**: Strings can be compared using the equals() method. For example, "hello".equals("world") returns false.
```
String str1 = "Hello, ";
String str2 = "world!";
String str3 = str1 + str2;
System.out.println(str3); // Output: "Hello, world!"

String s=new String("This is awesome");
System.out.println(s);
```

### StringBuilder
In Java, StringBuilder is a mutable sequence of characters. It is used to efficiently construct strings by adding, inserting, or deleting characters in a sequence. Unlike strings, StringBuilder can be modified in place, which makes it more efficient for tasks that involve manipulating strings.

Here is an example of how to use StringBuilder in Java:
```
StringBuilder sb = new StringBuilder();
sb.append("Hello"); // Append a string to the StringBuilder
sb.append(", ");
sb.append("world!");
String str = sb.toString(); // Convert the StringBuilder to a string
System.out.println(str); // Output: "Hello, world!"
```
* Pros:
1. **Mutable**: StringBuilder is a mutable class, which means that its contents can be modified. This is in contrast to the String class, which is immutable. 
2. **Efficient**: Because StringBuilder is mutable, it is more efficient than using the + operator to concatenate strings. When you use the + operator to concatenate strings, a new string is created each time, which can be slow and inefficient when concatenating many strings.
3. **Convenient**: StringBuilder provides a simple and convenient API for working with strings. It has methods for appending, inserting, and deleting characters, as well as methods for getting the length of the string and converting the StringBuilder to a regular string.

* Cons:
1. **Not thread-safe**: StringBuilder is not thread-safe, which means that it should not be used in multithreaded applications without proper synchronization. If multiple threads try to modify a StringBuilder object simultaneously, it can lead to data corruption and unexpected results.
2. **No compile-time checks**: Because StringBuilder is a mutable class, there are no compile-time checks to ensure that you are using it correctly. 
3. **Limited functionality**: StringBuilder provides a basic set of methods for manipulating strings, but it lacks many of the more advanced string manipulation capabilities that are available in regular expressions and other string libraries.

### StringBuffer
In Java, StringBuffer is another class that is similar to StringBuilder. It is also a mutable sequence of characters and is used for efficiently constructing strings by adding, inserting, or deleting characters in a sequence. The main difference between StringBuffer and StringBuilder is that StringBuffer is thread-safe, which means that it can be safely used in multithreaded applications.

Here is an example of how to use StringBuffer in Java:
```
StringBuffer sb = new StringBuffer();
sb.append("Hello"); // Append a string to the StringBuffer
sb.append(", ");
sb.append("world!");
String str = sb.toString(); // Convert the StringBuffer to a string
System.out.println(str); // Output: "Hello, world!"
```

* Pros:
1. **Thread-safe**: StringBuffer is thread-safe, which means that it can be safely used in multithreaded applications without causing data corruption or unexpected results.
2. **Mutable**: StringBuffer is also a mutable class, which means that its contents can be modified. 
3. **Efficient**: Because StringBuffer is mutable, it is more efficient than using the + operator to concatenate strings. 

* Cons:
1. **Not as efficient as StringBuilder**: While StringBuffer is efficient for string manipulations, it is not quite as efficient as StringBuilder. 
2. **Limited functionality**: StringBuffer provides a basic set of methods for manipulating strings, but it lacks many of the more advanced string manipulation capabilities that are available in regular expressions and other string libraries.

## String manipulation and various methods on String class.
String manipulation is a common task in programming, and Java provides a number of methods on the String class for manipulating strings. These are just a few examples of the methods available on the String class in Java. By using these and other methods, you can easily manipulate strings in a variety of ways to meet the needs of your application. 

Here are some of the most commonly used methods:

* **length()**: Returns the length of the string.

* **charAt(int index)**: Returns the character at the specified index.

* **substring(int beginIndex)**: Returns a substring starting from the specified index to the end of the string.

* **substring(int beginIndex, int endIndex)**: Returns a substring starting from the specified begin index and ending at the specified end index.

* **indexOf(String str)**: Returns the index of the first occurrence of the specified substring in the string, or -1 if it is not found.

* **lastIndexOf(String str)**: Returns the index of the last occurrence of the specified substring in the string, or -1 if it is not found.

* **startsWith(String prefix)**: Returns true if the string starts with the specified prefix, and false otherwise.

* **endsWith(String suffix)**: Returns true if the string ends with the specified suffix, and false otherwise.

* **toUpperCase()**: Returns a new string with all the characters converted to uppercase.

* **toLowerCase()**: Returns a new string with all the characters converted to lowercase.

* **trim()**: Returns a new string with leading and trailing whitespace removed.

* **replace(char oldChar, char newChar)**: Returns a new string with all occurrences of the specified old character replaced by the new character.

* **replaceAll(String regex, String replacement)**: Returns a new string with all occurrences of the specified regular expression replaced by the replacement string.

* **split(String regex)**: Splits the string into an array of substrings using the specified regular expression as the delimiter.

* **join(CharSequence delimiter, CharSequence... elements)**: Joins the specified elements into a single string separated by the specified delimiter.

## String and Memory
In Java, strings are represented as objects of the String class, and they are stored in the heap memory. Each String object consists of two parts:
* A reference to the character array that holds the string's value.
* The length of the string.

As we know both Stack and Heap space are part of Java Virtual Machine (JVM) But these memory spaces are used for different purposes. Stack space contains specific values that are short-lived whereas Heap space is used by Java Runtime to allocate memory to objects and JRE classes. In Java, strings are stored in the heap area.
 By the use of the ‘new’ keyword, the JVM will create a new string object in the normal heap area even if the same string object is present in the string pool.

![01](https://user-images.githubusercontent.com/93374839/221548825-5e2148f5-25ef-425e-8903-e0378d859eee.png)

Another important concept to be aware of when working with strings and memory in Java is string interning. String interning is a technique used by the JVM to reduce memory usage by storing only one copy of each unique string value in memory. When a string is created using string literals, the JVM checks if an identical string already exists in the string pool, and if so, it returns a reference to the existing string object instead of creating a new one. This can be especially useful when working with large numbers of string values that contain repeated data.

String objects in Java are also subject to garbage collection, just like any other object in the heap memory. When a string is no longer referenced by any variable in the program, it becomes eligible for garbage collection, and its memory can be reclaimed by the JVM.


***

# Dates
## Working with Dates, TimeZone
In Java, the Date class is used to represent a specific instant in time, accurate to the nearest millisecond. It is part of the java.util package and provides methods for working with dates and times. 

The Date class provides a number of methods for working with dates and times, including:

* **getTime()**: returns the number of milliseconds since January 1, 1970, 00:00:00 GMT represented by this Date object.
* **toString()**: returns a string representation of this Date object in the format "dow mon dd hh:mm:ss zzz yyyy" (where "dow" is the day of the week, "mon" is the month, "dd" is the day of the month, "hh:mm:ss" is the time in hours, minutes, and seconds, and "zzz" is the time zone).
* **before(Date when)**: returns true if this Date object represents a time before the specified Date object.
* **after(Date when)**: returns true if this Date object represents a time after the specified Date object.
* **equals(Object obj)** - This method checks whether this Date object is equal to the specified object.
* **hashCode()** - This method returns a hash code value for this Date object.
* **toInstant()** - This method converts this Date object to an Instant object.
```
public class DateExample {
  public static void main(String[] args) {
    // create a new Date object representing the current date and time
    Date now = new Date();
    System.out.println("Current date and time: " + now.toString());
  }
}
```
### TIMEZONE
In computing, a timezone is a region of the world where all clocks are set to the same standard time, usually based on the Coordinated Universal Time (UTC) or Greenwich Mean Time (GMT). Timezones are used to standardize time across the world and ensure that everyone is on the same page when it comes to scheduling events, communicating with others in different time zones, and more.

In Java, timezones are represented by the java.util.TimeZone class. This class provides methods to get information about a particular timezone, such as its display name, its offset from UTC, and the available IDs for the timezone.
```
import java.util.Date;
import java.util.TimeZone;

public class TimeZoneExample {
  public static void main(String[] args) {
    // create a new Date object representing the current date and time
    Date now = new Date();

    // get the default timezone
    TimeZone defaultTz = TimeZone.getDefault();

    // print out the current date and time in the default timezone
    System.out.println("Current date and time in default timezone: " + now.toString());

    // create a new timezone object for Pacific Standard Time (PST)
    TimeZone pst = TimeZone.getTimeZone("PST");

    // set the timezone for the Date object to PST
    now.setTime(now.getTime() + pst.getRawOffset());
    now.setHours(now.getHours() + pst.getDSTSavings());

    // print out the current date and time in PST
    System.out.println("Current date and time in PST: " + now.toString());
  }
}
```
## Date Parsing, Conversion
In Java, there are several ways to parse and convert dates. Here are some examples:

1. Using `SimpleDateFormat` class:
```
import java.text.SimpleDateFormat;
import java.util.Date;

public class DateConversionExample {
   public static void main(String[] args) {
      SimpleDateFormat formatter = new SimpleDateFormat("dd/MM/yyyy");
      String dateInString = "27/02/2023";
      try {
         Date date = formatter.parse(dateInString);
         System.out.println(date);
      } catch (Exception e) {
         e.printStackTrace();
      }
   }
}
```

Output : 
```
Mon Feb 27 00:00:00 UTC 2023
```


2. Using `LocalDate` and `DateTimeFormatter` classes:
```
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

public class DateConversionExample {
   public static void main(String[] args) {
      String dateInString = "27/02/2023";
      DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");
      try {
         LocalDate date = LocalDate.parse(dateInString, formatter);
         System.out.println(date);
      } catch (Exception e) {
         e.printStackTrace();
      }
   }
}
```
Output : 

```
2023-02-27
```

***

# Wrapper Classes
Wrapper classes in Java are a set of classes that allow primitive data types to be used as objects. In Java, primitive data types such as int, double, char, and boolean are not objects, and as such, they cannot be used directly in many of Java's built-in functions that require objects.

Wrapper classes provide a way to convert primitive data types into objects, so they can be used in situations where objects are required. The wrapper classes in Java include : `Integer`, `Double`, `Character`, `Boolean`, `Short`, `Long`, `Byte`, `Float`

Wrapper classes also provide useful methods for working with primitive data types. For example, the Integer class provides methods for converting between binary, octal, and hexadecimal formats, as well as methods for parsing strings into integer values.

## Creating Wrapper Objects
Wrapper classes in Java can be used in a variety of ways. Here are a few examples:
1. **Creating wrapper class objects**:
```
Integer myInt = new Integer(5);
```

2. **Converting primitive data types to wrapper class objects**:
To convert a primitive data type to an object of the corresponding wrapper class, you can use the valueOf() method of the wrapper class. 
```
int myInt = 5;
Integer myInteger = Integer.valueOf(myInt);
``` 

3. **Converting wrapper class objects to primitive data types**:
To convert an object of a wrapper class to the corresponding primitive data type, you can use the xxxValue() method of the wrapper class, where "xxx" is the name of the primitive data type. For example:
```
Integer myInteger = new Integer(5);
int myInt = myInteger.intValue();
```

4. **Using wrapper classes in collections**:
```
ArrayList<Integer> myList = new ArrayList<Integer>();
myList.add(new Integer(5));
```

## Autoboxing
Boxing is the process of converting a primitive type to its corresponding wrapper object. Unboxing is the reverse process of converting a wrapper object to its corresponding primitive type. This is particularly useful when using collections, which require objects rather than primitive types:
```
ArrayList<Integer> list = new ArrayList<>();
int num = 123;
list.add(num); // boxing
int result = list.get(0); // unboxing
```

## Unboxing
In Java, "unboxing" refers to the process of converting a wrapper class object to its corresponding primitive data type. For example, if you have an object of the Integer class, you can unbox it to its corresponding primitive int value.

Here is an example of unboxing in Java:
```
Integer numObj = new Integer(10); // create an Integer object
int num = numObj.intValue(); // unbox the Integer object to an int value
System.out.println(num); // prints "10"
```
* Note that starting with Java 5, Java supports automatic unboxing. This means that you can use a wrapper class object wherever a primitive value is expected, and Java will automatically unbox the object for you. 

Here is an example:
```
Integer numObj = new Integer(10); // create an Integer object
int num = numObj; // automatically unbox the Integer object to an int value
System.out.println(num); // prints "10"
```


## Wrapper Objects Conversion
Wrapper class objects can be easily converted to and from primitive data types and other wrapper class objects using the provided methods and constructors. These conversions are useful in various programming scenarios where the type of the data needs to be changed for further processing or to comply with method signatures.


Here are some examples of how to convert wrapper class objects:
1. **Converting a String to a wrapper class object**: Wrapper classes provide static valueOf() methods to convert strings to their corresponding wrapper class objects. For example, to convert a string "123" to an Integer object:
```
String str = "123";
Integer num = Integer.valueOf(str);
```
2. **Converting a wrapper class object to a primitive data type**: Wrapper classes provide methods to extract the primitive value from the object. For example, to extract the int value from an Integer object:
```
Integer num = new Integer(123);
int i = num.intValue();
```
3. **Converting a wrapper class object to a String**: Wrapper classes provide toString() method to convert an object to a String. For example, to convert an Integer object to a String:
```
Integer num = new Integer(123);
String str = num.toString();
```
4. **Converting a wrapper class object to a different type of wrapper class object**: Wrapper classes provide constructors that accept another wrapper class object. For example, to convert a Long object to an Integer object:
```
Long longNum = new Long(123);
Integer intNum = new Integer(longNum.intValue());
```


# Garbage Collection
* Garbage collection is the automatic process by which Java runtime system manages the memory used by a Java program. The garbage collector automatically identifies and releases the memory that is no longer used by the program, thus preventing memory leaks and other memory-related issues.

* In Java, all objects are stored in the heap memory. When an object is created, Java allocates memory for it in the heap. When the object is no longer needed, Java releases the memory it occupied in the heap. However, the Java program itself does not have direct control over when and how memory is allocated or released. Instead, Java runtime system uses a garbage collector to manage the memory.

* Java garbage collector works by periodically running in the background and identifying objects that are no longer in use by the program. An object is considered "garbage" if it cannot be accessed by any part of the program, meaning there are no references to it in the program. The garbage collector then frees up the memory occupied by the garbage objects so that it can be reused by the program.

* The garbage collector runs automatically, typically when the JVM detects that the heap is running out of memory. The JVM then runs the garbage collector to free up memory occupied by garbage objects.

## Java Memory Management Overview
Java Memory Management is the process of managing and optimizing the allocation and use of memory in a Java program. Memory management is a critical aspect of any programming language, as it can affect the performance, stability, and reliability of the program.

In Java, memory management is handled by the Java Virtual Machine (JVM). The JVM allocates and manages memory for the program, including the heap and the stack. The heap is where objects are allocated, and the stack is where method calls and local variables are stored.

Java uses automatic memory management, which means that the programmer does not have to explicitly allocate and deallocate memory. Instead, the JVM automatically manages memory by using a process called garbage collection.


# Collections and Generics
## HashCode & equals method
* In Java, the hashCode() method is used to get the hash code value of an object. The hash code value is an integer that represents the object's memory address. The hashCode() method is used to implement hash tables and other data structures that require quick lookup of objects. The hashCode() method is defined in the Object class and can be overridden in the subclass to provide a custom implementation.

* In Java, the equals() method is used to compare two objects for equality. The method is defined in the Object class and can be overridden in a subclass to provide a custom implementation. The default implementation of the equals() method in the Object class compares objects based on their memory address, which means that two objects are considered equal only if they refer to the same memory location.
Here is an Example : 
```
import java.util.*;
class Employee 
{
    private Integer id;
    private String name;
    public Employee()
    {
        this.id=0;
        this.name="";
    }
    public Employee(int id,String name)
    {
        this.id=id;
        this.name=name;
    }
    void setId(int id)
    {
        this.id=id;
    }
    void setName(String name)
    {
        this.name=name;
    }
    int getId()
    {
        return this.id;
    }
    String getName()
    {
        return this.name;
    }
    public int hashCode() 
    {
        int hashCode=0;
        Random random=new Random();
        hashCode=random.nextInt(6001) + name.hashCode();
        return hashCode;
    }
    public boolean equals(Object obj) 
    {
        if(obj==null || !(obj instanceof Employee)) return false;
        Employee other=(Employee)obj;
        return this.id==other.id && this.name.equals(other.name);
    }
}
class eg2psp
{
    public static void main(String gg[])
    {
        Employee e1=new Employee(101,"AAAAA");
        Employee e2=new Employee(102,"BBBBB");
        Employee e3=new Employee(103,"CCCCC");
        Employee e4=new Employee(104,"DDDDD");
        System.out.println(e1.hashCode());
        System.out.println(e2.hashCode());
        System.out.println(e1.equals(e4));
        System.out.println(e2.equals(e3));
    }
};
```

## Collections classes.
In Java, Collection classes are used to store and manipulate groups of objects. Java provides a wide range of collection classes that are implemented in the Java Collections Framework. The Java Collections Framework is a set of interfaces and classes that provide a standardized way to represent and manipulate groups of objects. Using collection classes in Java makes it easier to manipulate groups of objects as they provide a wide range of methods for adding, removing, and manipulating elements in the collection. Additionally, the collection classes are designed to be efficient and scalable, making them ideal for handling large amounts of data.

The Collection classes in Java can be broadly categorized into two types:
1. **Interfaces**: These are abstract data types that define the behavior of a collection, but do not provide a concrete implementation. Some of the commonly used interfaces in Java are List, Set, Map, Queue, and Deque.

2. **Classes**: These are concrete implementations of the interfaces that provide the actual implementation of the behavior defined in the interface. Some of the commonly used classes in Java are ArrayList, LinkedList, HashSet, TreeSet, HashMap, TreeMap, PriorityQueue, and ArrayDeque.

### **ArrayList** : 
In Java, ArrayList is a class that is used to implement the List interface. It is a dynamic array, which means that it can grow or shrink as needed. ArrayList provides a way to store and manipulate groups of objects. Here are some key features of the ArrayList class in Java:

1. **ArrayList is ordered**: Elements in an ArrayList are stored in the order in which they are added.
2. **ArrayList allows duplicates**: An ArrayList can contain duplicate elements.
3. **ArrayList is resizable**: The size of an ArrayList can be increased or decreased dynamically based on the number of elements added or removed.
4. **ArrayList is not thread-safe**: The ArrayList class is not synchronized, which means that it is not safe to use in a multi-threaded environment.
5. **ArrayList supports random access**: Elements in an ArrayList can be accessed using an index, which makes it easy to retrieve or modify elements at a specific position in the list.
Here's an example code snippet that shows how to use ArrayList in Java:
```
import java.util.*;
class eg1psp
{
    public static void main(String gg[])
    {
        ArrayList<String> names=new ArrayList<>();
        names.add("AAAAA");
        names.add("BBBBB");
        names.add("CCCCC");
        names.add("DDDDD");
        names.add("EEEEE");
        System.out.println(names.get(0));
        names.remove(2);
        System.out.println("****");
        for(String s:names) System.out.println(s);        
    }
};
```
### **LinkedList** : 
In Java, a LinkedList is a type of data structure that stores a sequence of elements, each of which contains a reference to the next element in the list. The first element in the list is called the head, and the last element is called the tail. Some of the features of a LinkedList in Java include:

1. **Dynamic size**: LinkedList in Java is a dynamic data structure that can grow or shrink in size during runtime.
2. **Efficient insertion and deletion**: LinkedList provides efficient insertion and deletion operations in comparison to other data structures like arrays.
3. **Not Synchronized**: LinkedList in Java is not synchronized, which means it is not thread-safe.
4. **Allows null values**: LinkedList allows null values, and you can add any number of null values to the list.
5. **Iteration**: You can traverse the elements of a LinkedList using iterators, which provide more control over the iteration process.
6. **Random access**: LinkedList does not provide random access to elements like an array, and you cannot access an element by its index directly. Instead, you have to traverse the list from the beginning or end to find an element.

Here's an example code snippet that shows how to use LinkedList in Java:
```
import java.util.*;
class eg1psp
{
    public static void main(String gg[])
    {
        LinkedList<Integer> list=new LinkedList<>();
        list.add(10);
        list.add(20);
        list.add(30);
        list.add(40);
        list.add(50);
        list.add(60);
        System.out.println(list.get(5));
        list.remove(2);
        System.out.println("***********");
        for(Integer i:list) System.out.println(i);
    }
};
```
### **HashSet**:
In Java, HashSet is a class that implements the Set interface and provides a way to store unique elements. It uses a hash table to store the elements and provides constant-time performance for the basic operations like add, remove, contains, and size. Here are the features of HashSet in Java:

1. **Implements the Set interface**: HashSet implements the Set interface in Java, which means that it provides a way to store a collection of unique elements.
1. **Stores unique elements**: HashSet does not allow duplicate elements to be added. If you try to add an element that already exists in the HashSet, it will not be added.
1. **Uses a hash table**: HashSet uses a hash table to store the elements. This makes the basic operations like add, remove, contains, and size very efficient with constant-time performance.
1. **Unordered collection**: HashSet does not maintain any order of elements in which they are added to the set. If you need an ordered collection, you can use LinkedHashSet instead.
1. **Allows null elements**: HashSet allows null elements to be added to the set.
1. **Iterating through elements**: You can use the enhanced for loop to iterate through the elements in the HashSet. The elements are not guaranteed to be in any specific order.
1. **Performance**: HashSet provides good performance for the basic operations like add, remove, contains, and size with constant-time performance. The performance may degrade if the hash table needs to be resized.

Here's an example code snippet that shows how to use HashSet in Java:
```
import java.util.*;
class eg1psp
{
    public static void main(String gg[])
    {
        HashSet<Integer> hs=new HashSet<>();
        hs.add(10);
        hs.add(20);
        hs.add(30);
        hs.add(40);
        hs.add(50);
        hs.add(10);
        hs.add(10);
        System.out.println(hs);
        System.out.println(hs.contains(100));
        System.out.println("Size : "+hs.size());
        System.out.println("**********");
        for(Integer i:hs) System.out.println(i);
    }
};
```
### **TreeSet**: 
In Java, TreeSet is a class that implements the SortedSet interface and provides a way to store elements in a sorted order. It uses a red-black tree to store the elements and provides log(n) time performance for the basic operations like add, remove, contains, and size. Here are the features of TreeSet in Java:

1. **Stores unique elements**: Like HashSet, TreeSet does not allow duplicate elements to be added. If you try to add an element that already exists in the TreeSet, it will not be added.
1. **Uses a Red-Black tree**: TreeSet uses a self-balancing binary search tree called Red-Black tree to store the elements. This allows the TreeSet to maintain the elements in a sorted order while still providing good performance for basic operations like add, remove, contains, and size.
1. **Iterator returns elements in sorted order**: The iterator of TreeSet returns the elements in sorted order.
1. **Subsets**: TreeSet provides methods to get a subset of the elements in the TreeSet based on a range of values.
1. **Performance**: TreeSet provides good performance for the basic operations like add, remove, contains, and size with log(n) time complexity. However, the performance may degrade if the Red-Black tree needs to be rebalanced.

Here's an example code snippet that shows how to use TreeSet in Java:
```
import java.util.TreeSet;

public class TreeSetExample {
    public static void main(String[] args) {
        // create a new TreeSet
        TreeSet<Integer> set = new TreeSet<Integer>();

        // add some elements to the TreeSet
        set.add(5);
        set.add(2);
        set.add(8);

        // print the TreeSet
        System.out.println("TreeSet: " + set);

        // check if an element is present in the TreeSet
        if (set.contains(2)) {
            System.out.println("TreeSet contains 2");
        }

        // remove an element from the TreeSet
        set.remove(8);

        // print the TreeSet again
        System.out.println("TreeSet after removing 8: " + set);

        // get the size of the TreeSet
        System.out.println("Size of TreeSet: " + set.size());

        // loop through the elements in the TreeSet
        System.out.println("Elements in TreeSet:");
        for (int element : set) {
            System.out.println(element);
        }

        // clear the TreeSet
        set.clear();

        // print the TreeSet after clearing it
        System.out.println("TreeSet after clearing: " + set);
    }
}
```

### **HashMap**:
In Java, HashMap is a class that implements the Map interface and provides a way to store key-value pairs. Here are the features of HashMap in Java:

1. **Stores key-value pairs**: HashMap is a class that implements the Map interface, which means that it provides a way to store and retrieve key-value pairs.
1. **Uses hashing**: HashMap uses hashing to store and retrieve the elements, which provides constant-time performance for the basic operations like put, get, remove, and size.
1. **Stores unique keys**: HashMap does not allow duplicate keys to be added. If you try to add a key that already exists in the HashMap, it will replace the existing value with the new value.
1. **Allows null keys and values**: HashMap allows null keys and values to be added to the map.
1. **Iterator is not sorted**: The iterator of HashMap does not return the elements in any particular order. If you need to iterate over the elements in a specific order, you can use a TreeMap instead.
1. **Resizeable**: HashMap is resizeable, which means that it can grow or shrink dynamically based on the number of elements in the map.

Here's an example code snippet that shows how to use HashSet in Java:
```
import java.util.*;
class eg1psp
{
    public static void main(String gg[])
    {
        HashMap<Integer,String> hm=new HashMap<>();
        hm.put(101, "AAAAA");
        hm.put(102, "BBBBB");
        hm.put(103, "CCCCC");
        hm.put(104, "DDDDD");
        hm.put(105, "EEEEE");
        System.out.println(hm);
        System.out.println(hm.containsKey(1002));
        System.out.println(hm.containsValue("AAAAA"));
        System.out.println(hm.size());
        hm.forEach((key,value)->{
            System.out.println("K : "+key+"V : "+value);
        });
    }
};
```

### **TreeMap**:
In Java, TreeMap is a class that implements the SortedMap interface and provides a way to store key-value pairs in a sorted order based on the keys. It uses a red-black tree data structure to store and retrieve the elements, and provides logarithmic-time performance. Here are the features of TreeMap in Java:

1. **Sorted order**: TreeMap is a class that implements the SortedMap interface, which means that it stores the elements in a sorted order based on the keys.
1. **Uses red-black tree**: TreeMap uses a red-black tree data structure to store and retrieve the elements, which provides logarithmic-time performance for the basic operations like put, get, remove, and size.
1. **Stores unique keys**: TreeMap does not allow duplicate keys to be added. If you try to add a key that already exists in the TreeMap, it will replace the existing value with the new value.
1. **Allows null keys**: TreeMap allows null keys to be added to the map, but if you try to access a null key, it will throw a NullPointerException.
1. **Iterator is sorted**: The iterator of TreeMap returns the elements in ascending order based on the keys.
1. **Resizeable**: TreeMap is resizeable, which means that it can grow or shrink dynamically based on the number of elements in the map.
1. **Performance**: TreeMap provides logarithmic-time performance for the basic operations like put, get, remove, and size, as long as the red-black tree is well-balanced.

Here's an example code snippet that shows how to use TreeMap in Java:
```
import java.util.*;
class eg1psp
{
    public static void main(String gg[])
    {
        TreeMap<Integer,String> tm=new TreeMap<>();
        tm.put(1001, "Tejasvi");
        tm.put(1002, "Saloni");
        tm.put(1003, "Shruti");
        tm.put(1004, "Rachna");
        tm.put(1005, "Sanskriti");
        tm.put(1006, "Neha");
        System.out.println(tm);
        System.out.println(tm.containsKey(1001));
        System.out.println(tm.containsValue("Nandini"));
        System.out.println("Size : "+tm.size());
        tm.forEach((k,v)->{
            System.out.println("K : "+k+", V: "+v);
        });
    }
};
```

### **PriorityQueue**:
In Java, PriorityQueue is a class that implements the Queue interface and stores the elements in a priority order. The elements are ordered based on their natural ordering or a custom Comparator that is provided when creating the PriorityQueue. Here are some of the key features of the PriorityQueue class in Java:

1. **Ordering**: PriorityQueue maintains the elements in a priority order, either using their natural ordering or a custom Comparator.
1. **Duplicates**: PriorityQueue allows duplicate elements to be added.
1. **Size**: PriorityQueue does not have a fixed size, and can grow dynamically as elements are added.
1. **Nulls**: PriorityQueue does not allow null elements to be added.
1. **Performance**: PriorityQueue provides O(log n) time complexity for adding and removing elements, and O(1) time complexity for accessing the head element.
1. **Implementation**: PriorityQueue is implemented as a heap data structure, which is a complete binary tree where each node has a value less than or equal to its children.

Here's an example code snippet that shows how to use TreeMap in Java:
```
import java.util.*;
class eg1psp
{
    public static void main(String gg[])
    {
        PriorityQueue<String> pq=new PriorityQueue<String>();
        pq.add("AAAAA");
        pq.add("BBBBB");
        pq.add("CCCCC");
        pq.add("DDDDD");
        pq.add("EEEEE");
        System.out.println("Queue : "+pq);
        System.out.println("Peeking : "+pq.peek());
        pq.remove("FFFFF");
        pq.remove("AAAAA");
        Iterator iterator=pq.iterator();
        while(iterator.hasNext())
        {
            System.out.println(iterator.next());
        }
    }
};
```

## Comparator and Comparable interfaces.

### Comparator
In Java, the Comparator interface is used to define a custom ordering for objects in a collection. A Comparator can be used to sort objects based on their properties, instead of relying on their natural ordering defined by the Comparable interface.

The Comparator interface has a single method, compare(), which takes two objects of the same type and returns an integer value that represents their ordering. The method returns a negative value if the first object is less than the second, a positive value if the first object is greater than the second, and zero if the objects are equal.


Here is an example of using a Comparator to sort a list of objects 
```
import java.util.*;
class Student
{
    public int rollNumber;
    public String name;
    Student()
    {
        this.rollNumber=0;
        this.name="";
    }
    Student(int rollNumber,String name)
    {
        this.rollNumber=rollNumber;
        this.name=name;
    }
};
class CustomComparator implements Comparator<Student>
{
    public int compare(Student s1,Student s2)
    {
        return s1.name.compareTo(s2.name);
    }
};
class eg1psp
{
    public static void main(String gg[])
    {
        Student s1=new Student(101,"AAAAA");
        Student s2=new Student(103,"CCCCC");
        Student s3=new Student(102,"BBBBB");
        Student s4=new Student(105,"EEEEE");
        Student s5=new Student(104,"DDDDD");
        List<Student> list=new ArrayList<>();
        list.add(s1);
        list.add(s2);
        list.add(s3);
        list.add(s4);
        list.add(s5);
        for(Student s:list)
        {
            System.out.println(s.rollNumber+" "+s.name);
        }
        Collections.sort(list,new CustomComparator());
        System.out.println("******");
        for(Student s:list)
        {
            System.out.println(s.rollNumber+" "+s.name);
        }
    }
}
```
### Comparable
In Java, "comparable" is an interface that allows objects to be compared with each other. The Comparable interface contains a single method called "compareTo," which compares the current object with the specified object and returns an integer value.

To implement the Comparable interface, a class must provide an implementation of the compareTo method. The compareTo method returns a negative integer, zero, or a positive integer, depending on whether the current object is less than, equal to, or greater than the specified object, respectively.

* Difference between Comparator and Comparable
Both Comparator and Comparable interfaces are used for comparing objects in Java, but they have some differences in their usage.

The Comparable interface is implemented by a class whose objects can be sorted automatically based on the natural ordering of the objects. The natural ordering is defined by the compareTo() method, which is implemented in the class. The compareTo() method compares the current object with the specified object and returns a negative integer, zero, or a positive integer, depending on whether the current object is less than, equal to, or greater than the specified object, respectively.

The Comparator interface is used when we want to sort objects based on some other criteria that is not their natural ordering. A Comparator provides a comparison function that is used to compare two objects of the same class. Unlike the Comparable interface, the Comparator interface is not implemented by the class itself but rather implemented as a separate class.

![01](https://user-images.githubusercontent.com/93374839/221835386-f59c95f8-7701-46e7-aa8f-910442952770.png)

## Generics
Generics in Java is a feature that allows us to parameterize types in classes, interfaces, and methods. It provides a way to write reusable code that can work with different types without the need for explicit casting or runtime errors.


When we use generics, we define a type parameter in angle brackets < >. The type parameter can be any valid Java identifier, and it represents a placeholder for a specific type. We can then use this type parameter in our class, interface, or method to specify the type of data it will work with.

```
import java.util.*;
class Box<T> 
{
    private T item;
    public Box(T item) 
    {
        this.item=item;
    }
    public T getItem() 
    {
        return item;
    }
    public void setItem(T item) 
    {
        this.item = item;
    }
};
class eg1psp
{
    public static void main(String gg[])
    {
        Box<Integer> b1=new Box<>(1001);
        System.out.println(b1.getItem());
        Box<String> b2=new Box<>("ThanosWasRight");
        System.out.println(b2.getItem());
    }
};
```

***

## File IO
File IO (Input/Output) in Java refers to the process of reading data from a file and writing data to a file. In Java, the standard library provides various classes and methods for performing file IO operations.

To perform file IO in Java, we need to follow these steps:

1. **Create a File Object**: The first step is to create a File object that represents the file we want to read from or write to. The File class is located in the java.io package.
2. **Open the file**: Once we have created the File object, we need to open the file using the appropriate class. To read from a file, we use a FileReader or a FileInputStream. To write to a file, we use a FileWriter or a FileOutputStream.
3. **Read or Write Data**: Once the file is open, we can start reading from or writing to the file using the appropriate method. For reading, we can use BufferedReader or Scanner classes to read the file line by line or character by character. For writing, we can use BufferedWriter or PrintWriter classes to write the data to the file.
4. **Close the file**: Once we are done reading from or writing to the file, we need to close the file using the close() method. This step is important to ensure that all the resources used by the file are freed up.


### Understanding of various File related classes
In Java, there are various file-related classes that are used for file input/output operations. Here are some of the commonly used file-related classes in Java along with their brief explanation and examples : 

1. **File** : The File class represents a file or directory in the file system. It provides methods to perform various operations on files and directories such as creating, deleting, renaming, and checking existence.
```
File file = new File("C:/Users/MyDocuments/myfile.txt");
```

2. **FileReader/FileWriter** : FileReader and FileWriter classes are used to read and write character-oriented data from and to a file, respectively.
```
FileReader reader = new FileReader("C:/Users/MyDocuments/myfile.txt");
FileWriter writer = new FileWriter("C:/Users/MyDocuments/myfile.txt");
```

3. **FileInputStream/FileOutputStream**: FileInputStream and FileOutputStream classes are used to read and write binary data from and to a file, respectively.
```
FileInputStream input = new FileInputStream("C:/Users/MyDocuments/myfile.txt");
FileOutputStream output = new FileOutputStream("C:/Users/MyDocuments/myfile.txt");
```

4. **PrintWriter**: The PrintWriter class is used to write formatted data to a file. It provides methods to print different types of data such as integers, doubles, strings, etc.
```
PrintWriter writer = new PrintWriter(new File("C:/Users/MyDocuments/myfile.txt"));
```

5. **RandomAccessFile**: The RandomAccessFile class is used to read and write data to a file at a specific position. It provides methods to seek to a specific position in a file and read/write data from/to that position.
```
RandomAccessFile file = new RandomAccessFile("C:/Users/MyDocuments/myfile.txt", "rw");
```

### Read/Write Files
Here's an example of how to read from a file in Java using a FileReader and a BufferedReader:
```
import java.io.*;
public class ReadFileExample {
   public static void main(String[] args) {
      try {
         File file = new File("example.txt");
         FileReader fileReader = new FileReader(file);
         BufferedReader bufferedReader = new BufferedReader(fileReader);
         String line;
         while ((line = bufferedReader.readLine()) != null) {
            System.out.println(line);
         }
         fileReader.close();
      } catch (IOException e) {
         e.printStackTrace();
      }
   }
}
```

Similarly, we can write to a file using a FileWriter and a BufferedWriter like this:
```
import java.io.*;
public class WriteFileExample {
   public static void main(String[] args) {
      try {
         File file = new File("example.txt");
         FileWriter fileWriter = new FileWriter(file);
         BufferedWriter bufferedWriter = new BufferedWriter(fileWriter);
         bufferedWriter.write("This is an example text.\n");
         bufferedWriter.write("This is the second line of the text.\n");
         bufferedWriter.close();
      } catch (IOException e) {
         e.printStackTrace();
      }
   }
}
```

### Various IO Stream Classes and their usages.
In Java, there are various I/O stream classes that are used to read and write data. Here's an overview of some of the commonly used I/O stream classes in Java:
1. **InputStream/OutputStream**: InputStream and OutputStream are abstract classes that are used to read and write bytes, respectively. These classes provide the basic functionality for reading and writing binary data.
```
InputStream is = new FileInputStream("file.txt");
int b;
while ((b = is.read()) != -1) {
    // Do something with the byte
}
is.close();
```

2. **Reader/Writer**: Reader and Writer are abstract classes that are used to read and write character-oriented data, respectively. These classes provide the basic functionality for reading and writing text data.
```
Reader reader = new FileReader("file.txt");
int c;
while ((c = reader.read()) != -1) {
    // Do something with the character
}
reader.close();
```

3. **BufferedInputStream/BufferedOutputStream**: BufferedInputStream and BufferedOutputStream classes are used to read and write buffered binary data from and to a file, respectively. Buffered input/output streams are faster than unbuffered streams because they reduce the number of disk reads/writes by reading/writing larger chunks of data.
```
InputStream is = new FileInputStream("file.txt");
BufferedInputStream bis = new BufferedInputStream(is);
int b;
while ((b = bis.read()) != -1) {
    // Do something with the byte
}
bis.close();
is.close();
```

4. **BufferedReader/BufferedWriter**: BufferedReader and BufferedWriter classes are used to read and write text data from and to a file, respectively. These classes provide buffered text I/O operations.
```
Reader reader = new FileReader("file.txt");
BufferedReader br = new BufferedReader(reader);
String line;
while ((line = br.readLine()) != null) {
    // Do something with the line
}
br.close();
reader.close();
```

### Class Hierarchy of various File IO classes.
The class hierarchy of various File IO classes in Java is as follows:

#### 1. **InputStream/OutputStream**:
* FilterInputStream/FilterOutputStream
* BufferedInputStream/BufferedOutputStream
* DataInputStream/DataOutputStream
* ObjectInputStream/ObjectOutputStream
* PrintStream
* PushbackInputStream/PushbackOutputStream


#### 2. **Reader/Writer**:
* InputStreamReader/OutputStreamWriter
* FileReader/FileWriter
* BufferedReader/BufferedWriter
* CharArrayReader/CharArrayWriter
* StringWriter
* PrintWriter
* StringReader/StringWriter

#### 3. **File**:
* FileInputStream/FileOutputStream
* FileReader/FileWriter
* RandomAccessFile


***


## Java Stream API
Java Stream API is a powerful feature introduced in Java 8 that allows developers to process collections of data in a declarative manner. It provides a way to perform complex operations on data with concise, readable code. Streams in Java are a sequence of elements that can be processed in parallel or sequentially. The main goal of Streams is to provide a way to process large data sets without using loops or multiple iterations.


Streams are composed of three parts:
1. **Source**: This represents the input data set from which the stream is created.
2. **Intermediate operations**: These are the operations that transform or filter the data in the stream. Intermediate operations do not produce any result; they only modify the stream.
3. **Terminal operations**: These are the operations that produce a result or a side effect. Terminal operations are the final operation in the stream.


Here's an example of using Stream API to process a collection of numbers:
```
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

// Find the sum of all even numbers
int sum = numbers.stream()
                 .filter(n -> n % 2 == 0)
                 .mapToInt(Integer::intValue)
                 .sum();
                 
System.out.println("Sum of even numbers: " + sum);
```

### Lambda Expressions
Lambda expressions were introduced in Java 8 as a way to write more concise and functional code. A lambda expression is a way to express a method as an object without actually creating a new class. It is essentially a function that can be passed around as a value, just like any other object.
Syntax : 
```
(parameter1, parameter2) -> { code block }
```

Here's an example of a lambda expression:
```
List<String> names = Arrays.asList("John", "Jane", "Adam", "Eve");
names.sort((s1, s2) -> s1.compareTo(s2));
System.out.println(names);
```

### Functional Interfaces
Functional interfaces in Java are interfaces that have only one abstract method. They are used to represent a single unit of behavior that can be passed around as a value. Functional interfaces are an essential part of the Java 8 language, and they are widely used with lambda expressions to write concise and functional code.
```
@FunctionalInterface
interface MyFunction {
    int apply(int a, int b);
}
```
In the above example, we defined a functional interface MyFunction with a single abstract method apply. The @FunctionalInterface annotation is used to indicate that this interface is a functional interface. It is optional, but it helps to prevent accidental addition of new abstract methods to the interface.

Functional interfaces can be used in various ways, such as:
1. **Passing behavior to a method**: Functional interfaces can be used to pass behavior to a method that accepts a functional interface. Here's an example:
```
public static int performOperation(int a, int b, MyFunction function) {
    return function.apply(a, b);
}
int result = performOperation(10,5,(a,b)->a+b);
```

2. **Using method references**: Method references are a shorthand notation for lambda expressions that invoke a single method. Functional interfaces can be used with method references to create concise and readable code. Here's an example:
```
List<String> names = Arrays.asList("John", "Jane", "Adam", "Eve");
names.sort(String::compareTo);
System.out.println(names);
```

### Supplier, Consumer and BiConsumer
In Java, Supplier, Consumer, and BiConsumer are functional interfaces that are commonly used in functional programming. These interfaces represent functions that take no arguments and return a value, take one argument and return no value, and take two arguments and return no value, respectively.


1. `Supplier` 
Supplier is a functional interface that takes no arguments and returns a value of a specified type. It has a single abstract method called get, which takes no arguments and returns a value of the specified type. Here's an example that uses Supplier to generate a random number:
```
Supplier<Double> randomNumber = () -> Math.random();
double number = randomNumber.get(); // returns a random number between 0 and 1
```

2. `Consumer`
Consumer is a functional interface that takes one argument of a specified type and returns no value. It has a single abstract method called accept, which takes an argument of the specified type and performs an action on it. Here's an example that uses Consumer to print the elements of a list:
```
Consumer<String> printElement = str -> System.out.println(str);
List<String> strings = Arrays.asList("hello", "world");
strings.forEach(printElement); // prints "hello" and "world" to the console
```

3. BiConsumer is a functional interface that takes two arguments of specified types and returns no value. It has a single abstract method called accept, which takes two arguments of the specified types and performs an action on them. Here's an example that uses BiConsumer to print the keys and values of a map:
```
BiConsumer<String, Integer> printEntry = (key, value) -> System.out.println(key + ": " + value);
Map<String, Integer> map = new HashMap<>();
map.put("one", 1);
map.put("two", 2);
map.forEach(printEntry); // prints "one: 1" and "two: 2" to the console
```


### Predicate and BiPredicate
In Java, Predicate and BiPredicate are functional interfaces that represent boolean-valued functions that take one and two arguments respectively. These interfaces can be used to test a condition and return a boolean result.


Predicate is a functional interface that represents a function that takes one argument and returns a boolean result. It has a single abstract method called test, which takes an argument of the specified type and returns a boolean value indicating whether the condition is true or false. Here is an example that uses Predicate to check if a string is empty:
```
Predicate<String> isEmpty = str -> str.isEmpty();
boolean result = isEmpty.test(""); // returns true
```

BiPredicate is a functional interface that represents a function that takes two arguments and returns a boolean result. It has a single abstract method called test, which takes two arguments of the specified types and returns a boolean value indicating whether the condition is true or false. Here is an example that uses BiPredicate to check if two strings are equal:
```
BiPredicate<String, String> isEqual = (str1, str2) -> str1.equals(str2);
boolean result = isEqual.test("hello", "world"); // returns false
```

Here are some examples of the default and static methods provided by Predicate and BiPredicate:

1. *and*: Returns a composed predicate that represents a logical AND of this predicate and another predicate.
2. *or*: Returns a composed predicate that represents a logical OR of this predicate and another predicate.
3. *negate*: Returns a predicate that represents the logical negation of this predicate.
4. *isEqual*: A static method that can be used to create a specialized instance of a BiPredicate interface that tests for equality between two objects.



### Function and BiFunction
In Java, Function and BiFunction are functional interfaces that represent functions that take one and two arguments respectively and produce a result.


Function is a functional interface that represents a function that takes one argument and produces a result. It has a single abstract method called apply, which takes an argument of the specified type and returns a result of the specified type. Here is an example that uses Function to convert a string to an integer:
```
Function<String, Integer> stringToInt = str -> Integer.parseInt(str);
Integer result = stringToInt.apply("123"); // returns 123
```

BiFunction is a functional interface that represents a function that takes two arguments and produces a result. It has a single abstract method called apply, which takes two arguments of the specified types and returns a result of the specified type. Here is an example that uses BiFunction to concatenate two strings:
```
BiFunction<String, String, String> concatenate = (str1, str2) -> str1 + str2;
String result = concatenate.apply("Hello, ", "World!"); // returns "Hello, World!"
```

Here are some examples of the default and static methods provided by Function and BiFunction:

1. andThen: Returns a composed function that first applies the current function and then applies another function to the result.
2. compose: Returns a composed function that first applies another function to the input and then applies the current function to the result.
3. identity: Returns a function that simply returns its input argument.
4. apply: A static method that can be used to create a specialized instance of a Function or BiFunction interface based on a method reference.



### UnaryOperator and BinaryOperator
UnaryOperator and BinaryOperator are functional interfaces in Java that extend the Function interface. They are used to represent operations that take one or two arguments respectively and return a result of the same type as the arguments.

1. `UnaryOperator`: This functional interface represents an operation that takes a single argument and returns a result of the same type. It extends the Function interface by restricting the type of the input and output to be the same. Here's an example:
```
UnaryOperator<Integer> square = x -> x * x;
int result = square.apply(5);
```
* In the above example, we defined a UnaryOperator square that takes an integer and returns its square. We then called the apply method of the UnaryOperator with the integer 5 and stored the result in the result variable.


2. `BinaryOperator`: This functional interface represents an operation that takes two arguments of the same type and returns a result of the same type. It extends the BiFunction interface by restricting the type of the input and output to be the same. Here's an example:
```
BinaryOperator<Integer> sum = (x, y) -> x + y;
int result = sum.apply(5, 3);
```
* In the above example, we defined a BinaryOperator sum that takes two integers and returns their sum. We then called the apply method of the BinaryOperator with the integers 5 and 3 and stored the result in the result variable.


### Using Java Streams with Collections.
Java streams are a powerful feature introduced in Java 8 that enable functional-style operations on collections. Streams allow you to perform a sequence of operations on the elements of a collection, such as filtering, mapping, and reducing, in a concise and readable way.

Here's an example of using streams with collections in Java:
```
List<String> names = Arrays.asList("Alice", "Bob", "Charlie", "David", "Eve");

// Use streams to filter and map the elements of the list
List<String> filteredNames = names.stream()
    .filter(name -> name.length() > 4) // keep names with more than 4 characters
    .map(String::toUpperCase) // convert names to uppercase
    .collect(Collectors.toList()); // collect the filtered and mapped names into a new list

System.out.println(filteredNames); // prints ["CHARLIE", "DAVID"]
```

Here's a brief explanation of each of these operations:

* filter: This operation applies a predicate function to each element of the stream and returns a new stream that contains only the elements that satisfy the predicate. In this case, we keep only the names that have more than 4 characters.
* map: This operation applies a mapping function to each element of the stream and returns a new stream that contains the results of the mapping. In this case, we convert each name to uppercase using the toUpperCase method.
* collect: This operation collects the elements of the stream into a new collection. In this case, we use the toList method of the Collectors class to collect the filtered and mapped names into a new list.


1. **`Stream operations`**
Streams support two types of operations: intermediate operations and terminal operations. Intermediate operations transform a stream into another stream, while terminal operations produce a result or side effect, and end the stream. Some common intermediate operations include filter, map, flatMap, distinct, sorted, and peek. Some common terminal operations include forEach, collect, reduce, count, min, and max.

Here's an example that uses a combination of intermediate and terminal operations on a list of integers:
```
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
int sum = numbers.stream()
    .filter(n -> n % 2 == 0) // keep only even numbers
    .map(n -> n * n) // square each even number
    .reduce(0, Integer::sum); // sum the squared even numbers
System.out.println(sum); // prints 20
```

2. **`Parallel streams`**
Parallel streams allow you to perform stream operations in parallel, which can significantly improve the performance of certain types of operations on large collections. Here's an example that uses a parallel stream to calculate the sum of the squares of the first 10,000 positive integers:
```
long sum = IntStream.rangeClosed(1, 10000)
    .parallel() // use a parallel stream
    .mapToLong(n -> n * n) // square each number
    .sum(); // sum the squares
System.out.println(sum); // prints 333383335000
```

3. **`Collectors`**
Collectors are used in terminal operations to collect the elements of a stream into a collection, such as a list, set, or map. The Collectors class provides a set of static factory methods for creating collectors. Here's an example that uses a collector to group a list of names by their first letter:
```
List<String> names = Arrays.asList("Alice", "Bob", "Charlie", "David", "Eve");
Map<Character, List<String>> groups = names.stream()
    .collect(Collectors.groupingBy(name -> name.charAt(0)));
System.out.println(groups); // prints {A=[Alice], B=[Bob], C=[Charlie], D=[David], E=[Eve]}
```

***




## Serialization
Serialization in Java is the process of converting an object into a byte stream, which can then be stored in a file, sent over a network, or otherwise transported across a different system. Deserialization is the reverse process of converting a byte stream back into an object.

Here's an example of serialization in Java:
```
import java.io.*;

public class Person implements Serializable {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }

    public static void main(String[] args) throws IOException, ClassNotFoundException {
        Person person = new Person("Alice", 25);

        // serialize the person object to a byte stream
        ByteArrayOutputStream byteStream = new ByteArrayOutputStream();
        ObjectOutputStream objectStream = new ObjectOutputStream(byteStream);
        objectStream.writeObject(person);
        objectStream.close();

        // deserialize the byte stream back into an object
        byte[] bytes = byteStream.toByteArray();
        ByteArrayInputStream byteInputStream = new ByteArrayInputStream(bytes);
        ObjectInputStream objectInputStream = new ObjectInputStream(byteInputStream);
        Person deserializedPerson = (Person) objectInputStream.readObject();
        objectInputStream.close();

        System.out.println("Name: " + deserializedPerson.getName());
        System.out.println("Age: " + deserializedPerson.getAge());
    }
}
```
Serialization is a powerful feature of Java that allows objects to be easily transported and stored, but it has some limitations and potential issues, such as version compatibility, security, and performance. Careful consideration should be given to the design and implementation of serialized classes and the serialization process.


### ObjectOutputStream and ObjectInputStream.
ObjectOutputStream and ObjectInputStream are two classes in Java that are used to serialize and deserialize Java objects, respectively.

`ObjectOutputStream` provides methods to write primitive data types, arrays, strings, and objects to an output stream in a binary format. When writing an object, the ObjectOutputStream traverses the object's reference graph and writes each object to the stream in a depth-first manner, taking care to handle circular references and duplicate objects properly.

`ObjectInputStream` provides methods to read primitive data types, arrays, strings, and objects from an input stream in the same binary format used by ObjectOutputStream. When reading an object, the ObjectInputStream reconstructs the object graph in memory, using the class definitions and object data read from the stream.

Here is an example of how to use ObjectOutputStream and ObjectInputStream to serialize and deserialize a Java object:
```
import java.io.*;

public class SerializeDemo {

    public static void main(String[] args) {
        // create a Person object
        Person person = new Person("Alice", 25);

        // serialize the object to a file
        try (ObjectOutputStream out = new ObjectOutputStream(new FileOutputStream("person.ser"))) {
            out.writeObject(person);
            System.out.println("Person object serialized to person.ser file");
        } catch (IOException e) {
            e.printStackTrace();
        }

        // deserialize the object from the file
        try (ObjectInputStream in = new ObjectInputStream(new FileInputStream("person.ser"))) {
            Person deserializedPerson = (Person) in.readObject();
            System.out.println("Deserialized Person object: " + deserializedPerson);
        } catch (IOException | ClassNotFoundException e) {
            e.printStackTrace();
        }
    }

}

class Person implements Serializable {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }

    @Override
    public String toString() {
        return "Person{" +
                "name='" + name + '\'' +
                ", age=" + age +
                '}';
    }
}
```

### Object Graphs
In Java serialization, an object graph refers to a graph of related objects that need to be serialized together. When an object is serialized, all the objects referenced by it, directly or indirectly, are serialized too, forming an object graph.


Let's take an example to understand object graphs in Java serialization. Suppose we have two classes, Person and Address, where each Person object has a reference to an Address object. We want to serialize a Person object and ensure that the associated Address object is also serialized. Here's how we can achieve that:
```
import java.io.*;
class Address implements Serializable 
{
    private String street;
    private String city;
    public Address()
    {
        this.street="";
        this.city="";
    }
    public Address(String street, String city) 
    {
        this.street = street;
        this.city = city;
    }
    public void setStreet(String street)
    {
        this.street=street;
    }
    public void setCity(String city)
    {
        this.city=city;
    }
    public String getStreet()
    {
        return this.street;
    }
    public String getCity()
    {
        return this.city;
    }
};

class Person implements Serializable {
    private String name;
    private Address address;
    public Person()
    {
        this.name="";
        this.address=null;
    }
    public Person(String name, Address address) {
        this.name = name;
        this.address = address;
    }
    public void setName(String name)
    {
        this.name=name;
    }
    public void setAddress(Address address)
    {
        this.address=address;
    }
    public String getName()
    {
        return this.name;
    }
    public Address getAddress()
    {
        return this.address;
    }
};

class eg1psp 
{
    public static void main(String gg[]) 
    {
        Address address=new Address("123 Main St", "Anytown");
        Person person=new Person("John Doe", address);
        try 
        {
            FileOutputStream fileOut=new FileOutputStream("person.txt");
            ObjectOutputStream out=new ObjectOutputStream(fileOut);
            out.writeObject(person);
            out.close();
            fileOut.close();
            System.out.println("Serialized data is saved in person.txt");
        }catch(IOException i) 
        {
            System.out.println(i.getMessage());
        }
    }
}
```
In this example, we have two classes, Person and Address, which implement the Serializable interface. The Person class has a reference to an Address object, which is also serialized because it's part of the object graph.

In the main method, we create a Person object and serialize it to a file named person.ser. We use the ObjectOutputStream class to write the object to the file.

When the Person object is serialized, the associated Address object is also serialized because it's part of the object graph. When the Person object is deserialized, the associated Address object is also deserialized and reconstructed. This ensures that the entire object graph is preserved during serialization and deserialization.


### Using writeObject and readObject.
writeObject and readObject are methods in Java serialization that allow developers to customize the serialization and deserialization process for a specific class. These methods can be defined in a class that implements the Serializable interface, and they will be automatically called during the serialization and deserialization of that class's objects. These methods can be defined in a class that implements the Serializable interface, and they will be automatically called during the serialization and deserialization of that class's objects.

Here is some more information about these methods:


`writeObject(ObjectOutputStream out)`: This method is called by the serialization framework to write the state of an object to an ObjectOutputStream. The method can be used to customize the serialization process by writing additional data to the output stream or by modifying the state of the object before it is serialized. If this method is not defined, the serialization framework will serialize the object using its default serialization mechanism.

`readObject(ObjectInputStream in)`: This method is called by the serialization framework to read the state of an object from an ObjectInputStream. The method can be used to customize the deserialization process by reading additional data from the input stream or by modifying the state of the object after it is deserialized. If this method is not defined, the serialization framework will deserialize the object using its default deserialization mechanism.

Here's an example that shows how to use writeObject and readObject to customize the serialization and deserialization process for a Person class:

```
import java.io.*;
class Person implements Serializable 
{
    private String name;
    private int age;
    public Person()
    {
        this.name="";
        this.age=0;
    }
    public Person(String name, int age) 
    {
        this.name = name;
        this.age = age;
    }
    public void setName(String name)
    {
        this.name=name;
    }
    public void setAge(int age)
    {
        this.age=age;
    }
    public String getName()
    {
        return this.name;
    }
    public int getAge()
    {
        return this.age;
    }
    private void writeObject(ObjectOutputStream out) throws IOException 
    {
        out.writeObject(name);
        out.writeInt(age);
    }
    private void readObject(ObjectInputStream in) throws IOException, ClassNotFoundException
    {
        name=(String) in.readObject();
        age=in.readInt();
    }
    public String toString() 
    {
        return "Person [name=" + name + ", age=" + age + "]";
    }
};
class eg1psp
{
    public static void main(String gg[]) 
    {
        Person person = new Person("Bruce Wayne", 30);
        try 
        {
            FileOutputStream fileOut = new FileOutputStream("person.txt");
            ObjectOutputStream out = new ObjectOutputStream(fileOut);
            out.writeObject(person);
            out.close();
            fileOut.close();
            System.out.println("Serialized data is saved in person.txt");

            FileInputStream fileIn = new FileInputStream("person.txt");
            ObjectInputStream in = new ObjectInputStream(fileIn);
            Person newPerson = (Person) in.readObject();
            in.close();
            fileIn.close();
            System.out.println("Deserialized data:");
            System.out.println(newPerson);
        }catch(Exception ee) 
        {
            System.out.println(ee.getMessage());
        }
    }
};
```

***


## Inner Classes
In Java, an inner class is a class that is defined within the body of another class. Inner classes provide a way to logically group classes that are only used in one place, and they can help to keep code organized and modular.

### Regular Inner Classes
A regular inner class in Java is a non-static nested class that is defined inside another class. It has access to all members of the enclosing class, including private members. Here is an example of a regular inner class:
```
public class Outer 
{
    private int outerField;
    public class Inner {
        private int innerField;

        public Inner(int innerField) {
            this.innerField = innerField;
        }

        public void printFields() {
            System.out.println("outerField: " + outerField);
            System.out.println("innerField: " + innerField);
        }
    }

    public Outer(int outerField) {
        this.outerField = outerField;
    }

    public void callInner() {
        Inner inner = new Inner(42);
        inner.printFields();
    }

    public static void main(String[] args) {
        Outer outer = new Outer(10);
        outer.callInner();
    }
}
```
Output : 
```
outerField: 10
innerField: 42
```

* This demonstrates how the Inner class has access to both the private outerField and the private innerField. Note that in order to create an instance of the Inner class, we first need to create an instance of the Outer class. This is because the Inner class is tied to an instance of the Outer class, and it cannot exist on its own.

### Method-Local Inner Class
A method-local inner class is a type of inner class in Java that is defined inside a method. This type of inner class can only be accessed within the method in which it is defined and cannot be accessed outside of it.

Method-local inner classes are often used when a class needs to be defined to implement a particular behavior or to provide a specific functionality that is only needed within a particular method.

Here is an example of a method-local inner class:
```
public class OuterClass {

    public void outerMethod() {
        // Define a method-local inner class
        class InnerClass {
            public void innerMethod() {
                System.out.println("This is the inner method");
            }
        }
        
        // Create an instance of the inner class and call its method
        InnerClass inner = new InnerClass();
        inner.innerMethod();
    }
    
    public static void main(String[] args) {
        // Create an instance of the outer class and call its method
        OuterClass outer = new OuterClass();
        outer.outerMethod();
    }
}
```
Output : 
```
This is the inner method
```
* In this example, the InnerClass is defined inside the outerMethod of the OuterClass. The innerMethod of the InnerClass is called inside the outerMethod. Since the InnerClass is defined within the outerMethod, it cannot be accessed outside of it.

### Anonymous Inner Class
An anonymous inner class is a type of inner class in Java that does not have a name. It is defined and instantiated at the same time, often as a subclass of an existing class or an implementation of an interface.

Anonymous inner classes are commonly used when a class needs to be defined and used only once, without the need for creating a separate named class. They are often used in event handling, where a listener interface is implemented and registered with a GUI component, or in other situations where a small amount of behavior needs to be defined inline.

Here is an example of an anonymous inner class:
```
import java.awt.event.*;
import javax.swing.*;
public class AnonymousInnerClassExample 
{
    public static void main(String[] args) 
    {
        // Create an instance of the ActionListener interface using an anonymous inner class
        ActionListener listener = new ActionListener() 
        {
            @Override
            public void actionPerformed(ActionEvent e) 
            {
                System.out.println("Button clicked!");
            }
        };
        
        // Register the listener with a JButton
        JButton button = new JButton("Click me");
        button.addActionListener(listener);
    }
}
```
* In this example, an instance of the ActionListener interface is created using an anonymous inner class. The actionPerformed method of the ActionListener interface is implemented inline and printed a message to the console. The anonymous inner class is then registered with a JButton component using the addActionListener method.

### Static Inner Class
A static inner class is a type of inner class in Java that is defined as a static member of an outer class. Unlike non-static inner classes, a static inner class can be instantiated without an instance of the outer class.

Static inner classes are often used when a class needs to be associated with an outer class, but does not depend on any instance-specific information. They can be used to group related classes together in a single file, and can improve encapsulation by limiting the visibility of the inner class to the outer class and other classes within the same package.

Here is an example of a static inner class:
```
public class OuterClass {

    private static int staticOuterVariable = 10;
    private int instanceOuterVariable = 20;
    
    // Define a static inner class
    public static class StaticInnerClass {
        public void printVariables() {
            // Access the static and instance variables of the outer class
            System.out.println("Static outer variable: " + staticOuterVariable);
            // Cannot access instanceOuterVariable here as it is not a static variable
        }
    }
    
    public static void main(String[] args) {
        // Create an instance of the static inner class and call its method
        StaticInnerClass staticInner = new StaticInnerClass();
        staticInner.printVariables();
    }
}
```
* In this example, the StaticInnerClass is defined as a static member of the OuterClass. The printVariables method of the StaticInnerClass accesses the static and instance variables of the OuterClass, but it cannot access non-static instance variables of the outer class. An instance of the StaticInnerClass is created and its method is called in the main method of the OuterClass.


***

## Threads
In computing, a thread is a basic unit of execution within a process. A thread is a sequence of instructions that can be executed independently and concurrently with other threads within the same process.

In Java, threads are implemented using the Thread class, which provides methods for creating and managing threads. When a Java program is executed, a main thread is created automatically to execute the main method of the program. Additional threads can be created by instantiating objects of the Thread class and passing a Runnable object to the constructor or by extending the Thread class itself and overriding the run method.

Java threads can be used for a variety of purposes, including parallel processing, managing user interfaces, performing background tasks, and more. However, care must be taken to avoid issues such as race conditions, deadlocks, and other synchronization problems that can occur when multiple threads access shared resources concurrently.

Here is an example of using threads in Java:
```
public class MyThread implements Runnable {
    @Override
    public void run() {
        // Code to be executed by the thread
        for (int i = 0; i < 10; i++) {
            System.out.println("Thread " + Thread.currentThread().getId() + ": " + i);
        }
    }
    
    public static void main(String[] args) {
        // Create a new thread and start it
        Thread thread = new Thread(new MyThread());
        thread.start();
        
        // Execute code on the main thread
        for (int i = 0; i < 10; i++) {
            System.out.println("Main thread: " + i);
        }
    }
}
```

### Creating Threads and starting.
In Java, threads can be created and started using the Thread class. There are two ways to create a thread in Java: by implementing the Runnable interface and passing an instance of the implementing class to the Thread constructor, or by extending the Thread class itself and overriding its run method.

Here is an example of creating and starting a thread by implementing the Runnable interface:
```
public class MyRunnable implements Runnable {
    public void run() {
        System.out.println("Thread is running");
    }

    public static void main(String args[]) {
        MyRunnable myRunnable = new MyRunnable();
        Thread thread = new Thread(myRunnable);
        thread.start();
    }
}
```
In this example, the MyRunnable class implements the Runnable interface and overrides its run method to print a message to the console. The main method creates an instance of MyRunnable, creates a new Thread object by passing the MyRunnable instance to its constructor, and then starts the thread using the start method of the Thread class.


Here is an example of creating and starting a thread by extending the Thread class:
```
public class MyThread extends Thread {
    public void run() {
        System.out.println("Thread is running");
    }

    public static void main(String args[]) {
        MyThread myThread = new MyThread();
        myThread.start();
    }
}
```

In this example, the MyThread class extends the Thread class and overrides its run method to print a message to the console. The main method creates an instance of MyThread and then starts the thread using the start method of the Thread class.


### Thread States
Thread states refer to the different stages that a thread can be in during its execution. Here are some common thread states:

1. **New**: A thread is in this state when it has been created, but not started yet.
2. **Runnable**: A thread is in this state when it has been started and is ready to run, but the operating system has not yet assigned it CPU time.
3. **Running**: A thread is in this state when the operating system has assigned it CPU time and it is currently executing.
4. **Blocked**: A thread is in this state when it is waiting for a resource or event to become available. For example, if a thread tries to read from a file that is not yet available, it will be blocked until the file becomes available.
5. **Waiting**: A thread is in this state when it is waiting for another thread to perform a certain action. For example, if one thread is waiting for another thread to finish executing before it can continue, it will be in the waiting state.
6. **Timed waiting**: A thread is in this state when it is waiting for a certain amount of time. For example, if a thread needs to wait for 5 seconds before it can continue, it will be in the timed waiting state.
7. **Terminated**: A thread is in this state when it has finished executing and has been terminated.


### Sleep, notify, notifyAll, yield, join methods
Sleep, notify, notifyAll, yield, and join are methods in Java that are used to control the behavior of threads. These methods are important in multithreaded programming to coordinate the execution of threads and prevent race conditions or other synchronization issues. Developers need to use these methods appropriately to ensure proper execution of their code.

Here's a brief overview of each:

1. `Sleep()`: The Sleep() method causes the currently executing thread to pause for a specified amount of time. This method is used to introduce a delay or to provide time for other threads to execute.
2. `Notify()`: The Notify() method wakes up a single thread that is waiting on the object's monitor. If multiple threads are waiting, only one of them will be notified and the rest will continue to wait.
3. `NotifyAll()`: The NotifyAll() method wakes up all the threads that are waiting on the object's monitor. All threads will compete for the monitor and the one that acquires it will continue executing.
4. `Yield()`: The Yield() method causes the currently executing thread to pause temporarily and give other threads a chance to execute. If there are no other threads waiting, the current thread will continue executing.
5. `Join()`: The Join() method waits for the thread on which it is called to complete its execution. If a thread calls Join() on another thread, it will pause its own execution until the other thread completes.

```
public class ExampleThread extends Thread 
{
    private int number;
    private ExampleThread nextThread;
    public ExampleThread(int number) 
    {
        this.number=number;
    }
    public void setNextThread(ExampleThread nextThread) 
    {
        this.nextThread=nextThread;
    }
    public void run() 
    {
        System.out.println("Thread " + number + " started.");
        try 
        {
            Thread.sleep(1200);
        }catch(InterruptedException e) 
        {
            e.printStackTrace();
        }
        if(nextThread!=null) 
        {
            synchronized(nextThread) 
            {
                System.out.println("Thread " + number + " notifying next thread.");
                nextThread.notify();
            }
        }
    }
    public static void main(String[] args) 
    {
        ExampleThread thread1=new ExampleThread(1);
        ExampleThread thread2=new ExampleThread(2);
        ExampleThread thread3=new ExampleThread(3);

        thread1.setNextThread(thread2);
        thread2.setNextThread(thread3);
        thread3.setNextThread(null);
        thread1.start();
        try 
        {
            synchronized(thread1) 
            {
                thread1.wait();
                System.out.println("Thread 1 finished waiting.");
            }
            synchronized(thread2) 
            {
                thread2.wait();
                System.out.println("Thread 2 finished waiting.");
            }
            synchronized(thread3) 
            {
                thread3.wait();
                System.out.println("Thread 3 finished waiting.");
            }
        }catch(InterruptedException e) 
        {
            e.printStackTrace();
        }
        System.out.println("All threads finished.");
    }
};
```

### Synchronization
In Java, synchronization is a technique that is used to control the access of multiple threads to shared resources. When multiple threads access a shared resource simultaneously, it can lead to race conditions and other synchronization issues. Synchronization allows us to ensure that only one thread can access a shared resource at a time, preventing these issues from occurring.

Synchronization in Java is achieved using the "synchronized" keyword. When a method or block of code is declared as synchronized, only one thread can execute it at a time. Other threads that try to access the synchronized code will be blocked until the executing thread has completed.

Here's an example of a synchronized method:

```
public class Counter {
    private int count = 0;

    public synchronized void increment() {
        count++;
    }

    public int getCount() {
        return count;
    }
}
```
* In this example, the increment() method is declared as synchronized. This means that only one thread can execute it at a time. When a thread enters the synchronized block, it acquires the lock on the object and all other threads that try to enter the same synchronized block are blocked until the lock is released.

Synchronization is important in multithreaded programming to ensure that shared resources are accessed safely and without any race conditions or synchronization issues. However, excessive synchronization can lead to performance issues, as threads will have to wait for the lock to be released before they can execute the synchronized code. Therefore, synchronization should be used judiciously and only when it is necessary to ensure thread safety.


### Locks
Locks are another mechanism that can be used for synchronization in Java. They provide more flexibility and control than the synchronized keyword, allowing for more complex synchronization scenarios.

A lock is an object that can be acquired and released by threads. When a thread acquires a lock, it gains exclusive access to a shared resource and prevents other threads from accessing it. The lock can then be released when the thread is finished with the shared resource, allowing other threads to acquire the lock and access the resource.

The most common implementation of a lock in Java is the ReentrantLock class. Here's an example of how it can be used:
```
import java.util.concurrent.locks.*;

public class Counter {
    private int count = 0;
    private Lock lock = new ReentrantLock();

    public void increment() {
        lock.lock();
        try {
            count++;
        } finally {
            lock.unlock();
        }
    }

    public int getCount() {
        return count;
    }
}
```
In this example, we create a ReentrantLock object and use it to synchronize access to the count variable. The increment() method acquires the lock by calling lock() on the lock object, and releases it by calling unlock() in a finally block. This ensures that the lock is always released, even if an exception is thrown.

* Locks provide more control than the synchronized keyword, as they allow us to specify the order in which threads should be granted access to the shared resource. They also support more advanced features, such as the ability to interrupt a thread that is waiting for a lock, or the ability to try to acquire a lock without blocking.

* However, locks can also be more difficult to use correctly than the synchronized keyword, as they require explicit locking and unlocking, which can lead to errors if not done correctly. Therefore, it's important to use locks judiciously and only when they are necessary for complex synchronization scenarios.


### Thread Interaction
Thread interaction refers to the ability of multiple threads to communicate and coordinate with each other in order to achieve a common goal. In Java, there are several mechanisms that can be used for thread interaction, including:

1. **wait() and notify() methods**: These methods are used to implement a simple form of thread coordination, where one or more threads wait for a certain condition to be met before continuing their execution. The wait() method causes the current thread to wait until another thread calls notify() on the same object. The notify() method wakes up one of the waiting threads.

2. **join() method**: The join() method is used to wait for a thread to complete its execution before continuing with the current thread. When a thread calls join() on another thread, it blocks until the other thread completes.

3. **Thread.sleep() method**: The Thread.sleep() method is used to pause the execution of a thread for a certain amount of time. This can be used to introduce delays or to temporarily yield the CPU to other threads.

4. **Inter-thread communication using shared variables**: Threads can communicate with each other by sharing variables. However, this can lead to synchronization issues if the variables are not accessed in a thread-safe manner.

Here's an example of how wait() and notify() can be used for thread interaction:
```
public class Message 
{
    private String message;
    private boolean empty = true;

    public synchronized String read() 
    {
        while(empty) 
        {
            try 
            {
                wait();
            }catch(InterruptedException e) 
            {}
        }
        empty=true;
        notifyAll();
        return message;
    }

    public synchronized void write(String message) 
    {
        while(!empty) 
        {
            try 
            {
                wait();
            }catch(InterruptedException e) {}
        }
        empty=false;
        this.message=message;
        notifyAll();
    }
}
```
In this example, we have a Message object that can be read and written by multiple threads. The read() method waits until there is a message to read, while the write() method waits until there is space to write a new message. The wait() and notifyAll() methods are used to coordinate the threads and ensure that they don't access the shared resource simultaneously.

* Thread interaction is an important aspect of multithreaded programming, as it allows threads to work together to achieve a common goal. However, it can also be a source of synchronization issues and other threading problems, so it's important to use these mechanisms judiciously and in a thread-safe manner.