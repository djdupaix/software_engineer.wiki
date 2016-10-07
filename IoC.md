## Inversion of Control

Inversion of Control is a distinguishing characteristic between a framework and a library. Where a library provides callable functions imported to the application program, a framework plugs in code to be called. The framework uses handlers to detect events and call code as a service response to a request. It conforms to the principle of separating configuration from use.

*"One important characteristic of a framework is that the methods defined by the user to tailor the framework will often be called from within the framework itself, rather than from the user's application code. The framework often plays the role of the main program in coordinating and sequencing application activity. This inversion of control gives frameworks the power to serve as extensible skeletons. The methods supplied by the user tailor the generic algorithms defined in the framework for a particular application."*

-- **Ralph Johnson** and **Brian Foote**

### Inversion of What?

The term begs the question "What aspect of control is being inverted?" Consider an early UI with textual prompts for a sequence of parameters. Such designs allowed application programs to control interfaces directly with tight coupling. In contrast, the underlying framework of graphical UIs provides fields and buttons tied to event handlers, which are in turn wired into your program components and services. In this sense, the main control of the program is being inverted from the application program to the framework and graphical interface it presents to users.

*"In the Java community there's been a rush of lightweight containers that help to assemble components from different projects into a cohesive application. Underlying these containers is a common pattern to how they perform the wiring, a concept they refer under the very generic name of Inversion of Control."*

-- **Martin Fowler**

### Dependency Injection

This pattern is also known by the more specific name of "Dependency Injection". This uses a separate assembler object to populate class fields from an appropriate implementation of an interface.

*"Any nontrivial application is made up of two or more classes that collaborate with each other to perform some business logic. Traditionally, each object is responsible for obtaining its own references to the objects it collaborates with (its dependencies). When applying DI, the objects are given their dependencies at creation time by some external entity that coordinates each object in the system. In other words, dependencies are injected into objects."*

-- **Craig Walls**

DI follows three main techniques for injection:

> **Constructor Injection**

>> In this model the object has a single constructor and no defaults where all of the collaborators and values need to be supplied before you can instantiate the object.

> **Setter Injection**

>> This model has no argument-constructors which create objects with “reasonable-defaults” . The user of such objects can then call setters to override the object collaborators in order to wire the object graphs together or to replace the key collaborators with test-doubles.

> **Interface Injection**

>> This registers the injectors that will inject the dependent components.

### Hollywood Principle

*"Don't call us, we'll call you (Hollywood's Law): A tool should arrange for Tajo to notify it when the user wishes to communicate some event to the tool, rather than adopt an 'ask the user for a command and execute it' model."*

-- **Richard Sweet**

===
### IoC References:

[Spring in Action, 2nd Ed.](https://www.amazon.com/Spring-Action-Craig-Walls/dp/1933988134?ie=UTF8&s=books&qid=1201062928&sr=8-1)

[Java World](http://www.javaworld.com/article/2071914/excellent-explanation-of-dependency-injection--inversion-of-control-.html)

[IoC Containers and DI Pattern](http://www.martinfowler.com/articles/injection.html)

[Inversion of Control](http://martinfowler.com/bliki/InversionOfControl.html)

[Designing Reusable Classes](http://www.laputan.org/drc/drc.html)

[Hollywood Principle](http://www.digibarn.com/friends/curbow/star/XDEPaper.pdf)

[Wikipedia](https://en.wikipedia.org/wiki/Inversion_of_control)

[Injection Types](http://misko.hevery.com/2009/02/19/constructor-injection-vs-setter-injection/)