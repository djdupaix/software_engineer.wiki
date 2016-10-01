## The 4 Pillars of Object Oriented Programming (OOP)

OOP refers to a pattern of development that is followed by many languages, especially Java. OOP is fundamentally different than Structured Programming, which was widely used for some years mainly with C.

### The OOP Standard is based on 4 Pillars:

> 1 - **Abstraction**

>> Abstraction is a process of exposing essential features of an entity while hiding other irrelevant details. This reduces code complexity while at the same time improving its aesthetic appeal.

>> Abstraction is one of the most important points within any object-oriented language. As we are dealing with a representation of a real object (which names the paradigm), we have to imagine what that object will perform within our system. There are three points that should be taken into consideration in this abstraction.

>>> 1 - Give an identity to the created object. This identity must be unique within the system so there is no conflict. In most languages, there is the concept of packages (or namespaces). In these languages, the identity of the object cannot be repeated within the package, not necessarily the entire system.

>>> 2 - Define the characteristics of the object. As in the real world, every object has elements that define it. Within the object-oriented programming, these characteristic properties are named. For example, the properties of an object "Dog" could be "Size", "Race" and "Age".

>>> 3 - Define the actions that the object will perform. These actions, or events, are called methods. These methods can vary widely, ranging from "TurnOn()" in a lamp object to "Bark()" in a dog object.

> 2 - **Encapsulation**

>> Encapsulation is one of the main techniques that defines object-oriented programming. It is one of the elements that add security to the application in object-oriented programming by hiding the properties, creating a sort of black box.

>> Most object-oriented languages implement encapsulation based on private functions with special methods called getters and setters. This approach prevents direct access to the object's properties by adding another application security layer.

>> The real world also has encapsulation of elements. For example, consider using a remote to turn on the television. The remote signals the television externally but the response and power-on operation is internal. In this sense, the television methods are encapsulated.

>> This also relates to Data Hiding. Encapsulation is when you hide your modules' internal data and all other implementation details/mechanism from other modules. It also restricts access to certain properties or components. However, Encapsulation is not Data Hiding. Rather, Data Hiding is a result of proper Encapsulation.

> 3 - **Inheritance**

>> This is the ability of creating a new class from an existing one. Such code reuse is one of the great advantages of object-oriented programming. This feature optimizes the production time and the application code lines.

>> To understand this feature, let's imagine a family: a child, for example, inherits characteristics from their parents. Parents, in turn, have inherited something from the grandparents, which was also inherited by the child, and so on. In object-oriented programming the question is exactly that. Objects down the hierarchy will inherit characteristics of all the objects above it, their "ancestors". Inheritance of characteristics from a parent object is considered direct object inheritance, while those from other objects are considered indirect inheritance. For example, in a family a child inherits their parent directly and indirectly from their grandfather and great-grandfather.

> 4 - **Polymorphism**

>> In a nutshell this means that a subclass can define its own unique behavior and still share the same functionalities or behavior of its parent/base class.

>> In nature some animals can change shape as needed. It is from this idea that polymorphism is used in object-orientated programming. Although child objects inherit the characteristics and actions of their "ancestors", in some cases it is necessary that the actions of a method be different. In other words, polymorphism consists of changing the inner workings of a method inherited from a parent object. In Java the "@Override" attribute is used for this. Method overloading is an independent feature of some programming languages.

### 4 Pillars References:

[Mr. Bool](http://mrbool.com/the-4-pillars-of-object-oriented-programming-in-java/33900)

[Standard of Norms](https://standardofnorms.wordpress.com/2012/09/02/4-pillars-of-object-oriented-programming/)