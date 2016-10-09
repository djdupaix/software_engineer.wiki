## Inversion of Control

Inversion of Control is a distinguishing characteristic between a framework and a library. Where a library provides callable functions imported to the application program, a framework plugs in code to be called. The framework uses handlers to detect events and call code as a service response to a request. It conforms to the principle of separating configuration from use.

The main idea behind Inversion of Control as a concept is that component dependencies, life-cycle events, and configuration reside outside of the components themselves in the framework. This may sound like giving up too much control, but in fact it can make code more manageable, more testable, and more portable.

*"One important characteristic of a framework is that the methods defined by the user to tailor the framework will often be called from within the framework itself, rather than from the user's application code. The framework often plays the role of the main program in coordinating and sequencing application activity. This inversion of control gives frameworks the power to serve as extensible skeletons. The methods supplied by the user tailor the generic algorithms defined in the framework for a particular application."*

-- **Ralph Johnson** and **Brian Foote**

### Inversion of What?

The term begs the question "What aspect of control is being inverted?" Consider an early UI with textual prompts for a sequence of parameters. Such designs allowed application programs to control interfaces directly with tight coupling. In contrast, the underlying framework of graphical UIs provides fields and buttons tied to event handlers, which are in turn wired into your program components and services. In this sense, the main control of the program is being inverted from the application program to the framework and graphical interface it presents to users.

*"In the Java community there's been a rush of lightweight containers that help to assemble components from different projects into a cohesive application. Underlying these containers is a common pattern to how they perform the wiring, a concept they refer under the very generic name of Inversion of Control."*

-- **Martin Fowler**

### Dependency Inversion

In *“The Dependency Inversion Principle”* (or DIP), **Robert Martin** identified three defining factors of “bad code”:

1. **Rigidity** - It is hard to change because every change affects too many other parts of the system

2. **Fragility** - When you make a change, unexpected parts of the system break

3. **Immobility** - It is hard to reuse in another application because it cannot be disentangled from the current application

According to Martin, inter-dependency causes these coding problems (called RFI for Rigidity, Fragility, and Immobility). To fix RFI issues in your object-oriented code, DIP has two basic rules:

> 1st - **High level modules should not depend upon low level modules, both should depend upon abstractions.**

>> In other words, high level modules – which contain business logic and all of the important meat of an application – should not depend on lower level components. The reason for this is that changes in lower level components could then affect the higher level components as well. This is the defining concept behind dependency inversion, the prevailing wisdom that higher-level modules being dependent on lower-level modules is a bad idea.

> 2nd -  **Abstractions should not depend upon details, details should depend upon abstractions.**

>> Said another way, before beginning to code to the abstraction – the interface or abstract class - find the common behaviors in the code and work backwards. An interface or abstraction should cater to the intersection between the needs of business logic and the common behaviors of the lower level modules. Leave the details of how these behaviors are implemented to the implementation classes.

### Dependency Injection

IoC is an inherently broad concept and is often not used by frameworks in its entirety. The primary aspect of IoC which is utilized is referred to as DI or Dependency Injection. This focuses on injection of dependencies, or required resources, into the dependent components at run time. This uses a separate assembler object, or what is commonly referred to as a Factory, to populate class fields of a component from an appropriate implementation of an interface.

Dependency Injection takes the level of decoupling that began with the Dependency Inversion Principle one step further. In the case of a dependency injection-informed framework such as Spring, components are coded to interfaces. But now the IoC container manages the instantiation, management, and class casting of the implemented objects so that the application doesn't have to. This removes any true dependencies on low-level implemented classes.

*"Any nontrivial application is made up of two or more classes that collaborate with each other to perform some business logic. Traditionally, each object is responsible for obtaining its own references to the objects it collaborates with (its dependencies). When applying DI, the objects are given their dependencies at creation time by some external entity that coordinates each object in the system. In other words, dependencies are injected into objects."*

-- **Craig Walls**

### DI follows three main techniques for injection:

> 1st - **Constructor Injection**

>> In this model the object has a single constructor and no defaults where all of the collaborators and values need to be supplied before you can instantiate the object. The object is registered with the framework and the appropriate parameters are specified and can be created thru the framework, which also requests an instance of the object. The components being registered must implement a constructor, which injects the declared dependencies, either scalar values or object references, into the component. If the dependencies of an object are injected by calling the constructor of the class then the injection is called a Constructor Injection.

>> Constructor Injection is based around the principle of the "Good Citizen". The Good Citizen pattern was introduced by **Joshua Bloch** to describe objects that, upon creation, are fully set up and valid to use. In practice, this means that objects should not need additional methods to be called after instantiation in order to make them useable. The result is a certainty that a created object is immediately fit to use. This radically simplifies code and reduces the need for defensive coding checks, while at the same time making code more defensive as a whole. Such code is also very easy to test.

>> Spring has introduced support for this form of IoC but PicoContainer has been built around this principle.

>> Example from Oracle:

```Java
public class JDBCDataManager {
  private DataSource dataSource;
  public JDBCDataManager(DataSource dataSource) {
    this.dataSource = dataSource;
  } public void getData() {
    //use dataSource for something
  }
}
```

>> Rather than using a configuration file, PicoContainer uses some good old-fashioned Java to glue everything together:

```Java
//create a datasource bean
BasicDataSource dataSource = new BasicDataSource();
dataSource.setDriverClassName("com.mydb.jdbc.Driver");
dataSource.setUrl("jdbc:mysql://localhost:3306/mydb");
dataSource.setUsername("Bob");

//create the container
MutablePicoContainer pico = new DefaultPicoContainer();

//register components with container
ConstantParameter dataSourceParam = new ConstantParameter(dataSource);
String key = "DataManager";
Parameter[] params = {dataSourceParam};

/*
 * Now each request for a DataManager will instantiate
 * a JDBCDataManager object with our defined
 * dataSource object
 */
pico.registerComponentImplementation (key, JDBCDataManager.class,params);
```

>> To get instances of the JDBCDataManager object just reference the class by its key:

```Java
JDBCDataManager dm = (JDBCDataManager)pico.getComponentInstance(key);
```

>> Application code (apart from the Pico-specific configuration) is independent of the framework itself, and also provides the advantages inherited from the use of the Good Citizen pattern. In addition, given that PicoContainer only requires a constructor, there is much less provisioning for the use of an IoC framework than with Setter Injection IoC.

>> Potential downsides with this approach include that using constructors to maintain the dependencies can become more complex when using inheritance and it can cause issues if constructors are used for purposes other than simply initializing the object.

> 2nd - **Setter (Mutator) Injection**

>> This model has no argument-constructors and the user of such objects call setters to override the object collaborators in order to wire the object graphs together or to replace the key collaborators with test-doubles. It means the dependencies of an object are injected by calling the setter methods of that object and some external metadata is used to resolve dependencies. In Spring, this metadata takes the form of an XML configuration file. In the Spring bean class, a setter method is required for a property to inject its value by the Spring container. In Setter Injection, for each property of the Spring bean class a setter method is required. A Spring container can register a Setter Injection in a bean class by way of a <property> tag in the Spring configuration file. 

>> Example from Oracle:

```java
public class JDBCDataManager {
  private DataSource dataSource;
  public void setDataManager(DataSource dataSource {
    this.dataSource = dataSource;
  }
  public void getData() {
    //use dataSource for something 
  }
}
```

>> The JDBCDataManager component exposes its dataSource property to allow the framework to set it. In Spring this is done using an XML configuration file. The following example defines a data source bean, which can be reused by multiple components:

```xml
<bean id="myDataSource" class="org.apache.commons.dbcp.BasicDataSource">
  <property name="driverClassName">
    <value>com.mydb.jdbc.Driver</value>
  </property>
  <property name="url">
    <value>jdbc:mydb://server:port/mydb</value>
  </property>
  <property name="username">
    <value>root</value>
  </property>
</bean>
```

>> Next, the following defines an instance of a manager and passes in a reference to the data source:

```xml
<bean id="dataManager" class="example.JDBCDataManager">
  <property name="dataSource">
    <ref bean="myDataSource"/>
  </property>
</bean>
```

>> At runtime a JDBCDataManager class will be instantiated with the correct DataSource dependency resolved and the program will be able to access the bean via the Spring framework itself. The definition of dependencies in this way facilitates unit testing. Simply define an XML file for mock objects to replace the normal XML file.

>> Perhaps the main advantage of Setter Injection is that application code is not tied to the container in any way. Unfortunately this is also a downside because it is not immediately clear how this JDBCDataManager component relates to everything else. It almost seems as though the DataSource is being magically passed to the JDBCDataManager, as the dependency management is being done outside of the Java code. Another disadvantage is that Spring requires getters and setters for its dependency resolution. This requires exposing properties that might not otherwise be exposed, potentially breaking data encapsulation rules and increasing class interface complexity. With Spring's metadata being described in XML, it cannot be validated at compile time during normal Java compilation, meaning issues with broken dependencies can only be spotted at run time.

> 3rd - **Interface Injection**

>> This model is used to define and use interfaces for the dependency injection. The components must implement specific interfaces provided by their containers in order to be configured. The framework then registers the injectors that will inject the dependent components.

>> Example from Oracle:

```Java
import org.apache.avalon.framework.*; 

public class JDBCDataManager implements Serviceable {
  DataSource dataSource;
  public void service (ServiceManager sm) throws ServiceException {
    dataSource = (DataSource)sm.lookup("dataSource");
  }
  public void getData() {
    //use dataSource for something
  }
}
```

>> This form of IoC has been around for longer than the term IoC has been in use. Here components extend and implement specified interfaces, which then get called by the framework itself. The fact that the Avalon framework has been providing an IoC framework for several years now without generating nearly as much interest in the idea as either Spring or PicoContainer, is probably due to the downsides of this approach. The requirement to implement specific interfaces can give code a "bloated" feel, while at the same time coupling the application code to the underlying framework. The benefits provided by the previous two forms of IoC far outweigh those provided by this form of IoC.

### Hollywood Principle

At its most basic level, the principle is about reducing the coupling in a software system. It gets back to the well known phrase in software development: *loose coupling* and *high cohesion*. You can keep classes loosely *coupled* by ensuring that you don’t have unnecessary references and you are referencing classes and other subsystems properly. Although the Hollywood Principle does not dictate anything about cohesion, it is an important aspect too. *Cohesion* is about keeping your classes true to their intent and not allowing their behavior to expand beyond its core purpose. Like high coupling, low cohesion doesn’t tend to cause systems to be unstable or not work properly, but will likely lead to difficulty in maintaining the software.

One of the most popular ways to implement, or obey, the Hollywood principle is to use events or callbacks. A well known pattern that follows the Hollywood principle is the Observer pattern. This pattern allows one to observe the state of an object in a well defined and non obtrusive manner. It is typically implemented by injecting a callback object (**Observer**) into the class to be observed (**Subject**). The subject simply raises an event in all observers when its state changes. How the observer reacts to the event is outside the scope or care of the subject.

*"Don't call us, we'll call you (Hollywood's Law): A tool should arrange for Tajo to notify it when the user wishes to communicate some event to the tool, rather than adopt an 'ask the user for a command and execute it' model."*

-- **Richard Sweet**

### IoC in Action: The Data Access Object Pattern

The JDBCDataManager class used in the Oracle examples uses SQL to access data. How could the data be accessed via Hibernate or a JDO? The JDBCDataManager could be replaced with a new class, but a more elegant solution would be to use the Data Access Object (DAO) pattern. The DAO pattern defines a method by which normal value objects are used to set and retrieve data (think normal JavaBeans), and this access is done via an abstract Data Access Object.

The JDBCDataManager class used in the Oracle examples would remain unchanged. Add an Interface called DataManager, which will implement the data access methods. Also add a Hibernate implementation, HibernateDataManager. JDBCDataManager and HibernateDataManager become Data Access Objects.

Assuming IoC is already being used, changing which DAO to use is a breeze. Using Spring with the Oracle examples, Hibernate can be used instead of JDBC by simply changing the XML config to resolve to the HibernateDataManager rather than the JDBCDataManager class. Likewise for PicoContainer just register the HibernateDataManager class instead of the JDBCDataManager . When switching between DAO implementations, the application code will remain unchanged, assuming they are just expecting the DataManager interface rather than the JDBCDataManager implementation.

By using a DAO interface with two implementations, this combines the DAO pattern with the Abstract Factory pattern. In effect, the IoC frameworks are undertaking the role of the Factory itself. Using such a pattern during development makes moving to another persistence mechanism very easy, and can be of great use if the development environment uses a slightly different setup than the release environment. Both implementations of the DataManager can be in the same codebase, and switching between them becomes trivial.

===
### IoC References:

[Ralph Johnson and Brian Foote - Designing Reusable Classes](http://www.laputan.org/drc/drc.html)

[Martin Fowler - IoC Containers and DI Pattern](http://www.martinfowler.com/articles/injection.html)

[Martin Fowler - IoC](http://martinfowler.com/bliki/InversionOfControl.html)

[Spring By Example IoC, DIP, and DI](http://www.springbyexample.org/examples/core-concepts-dependency-injection-to-the-rescue.html)

[Oracle - IoC Blog](https://community.oracle.com/docs/DOC-983323)

[Craig Walls - Spring in Action, 2nd Ed.](https://www.amazon.com/Spring-Action-Craig-Walls/dp/1933988134?ie=UTF8&s=books&qid=1201062928&sr=8-1)

[Java World - IoC and DI](http://www.javaworld.com/article/2071914/excellent-explanation-of-dependency-injection--inversion-of-control-.html)

[Wikipedia - IoC](https://en.wikipedia.org/wiki/Inversion_of_control)

[Miško Hevery - Injection Types](http://misko.hevery.com/2009/02/19/constructor-injection-vs-setter-injection/)

[Java Easy - DI](http://javaeasy.weebly.com/dependency-injections.html)

[Geek Explains - IoC and DI](http://geekexplains.blogspot.com/2008/12/spring-ioc-inversion-of-control-di.html)

[Matthew Mead - Hollywood Principle](http://matthewtmead.com/blog/hollywood-principle-dont-call-us-well-call-you-4/)

[Richard Sweet - Hollywood Principle](http://www.digibarn.com/friends/curbow/star/XDEPaper.pdf)