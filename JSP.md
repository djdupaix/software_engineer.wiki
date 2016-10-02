## Java Server Pages Technology

JavaServer Pages (JSP) technology allows you to easily create web content that has both static and dynamic components. JSP technology makes available all the dynamic capabilities of Java Servlet technology but provides a more natural approach to creating static content.

The main features of JSP technology are as follows:

> A language for developing JSP pages, which are text-based documents that describe how to process a request and construct a response

> An expression language for accessing server-side objects

> Mechanisms for defining extensions to the JSP language

A JSP page is a text document that contains two types of text: static data, which can be expressed in any text-based format (such as HTML, SVG, WML, and XML), and JSP elements, which construct dynamic content.

Architecturally, JSP technology may be viewed as a high-level abstraction of Java servlets. JSPs are translated into servlets at runtime; each JSP servlet is cached and re-used until the original JSP is modified.

### JSP Life Cycle:

A JSP life cycle can be defined as the entire process from its creation until destruction, which is similar to a servlet life cycle with an additional step which is required to compile a JSP into servlet. The following are the 4 major phases:

> 1 - **Compilation**

>> When a browser asks for a JSP, the JSP engine first checks to see whether it needs to compile the page. If the page has never been compiled, or if the JSP has been modified since it was last compiled, the JSP engine compiles the page.

> 2 - **Initialization**

>> When a container loads a JSP it invokes the jspInit() method before servicing any requests. To perform JSP-specific initialization, override the jspInit() method:

```java
public void jspInit()
{
  // Initialization code...
}
```

>> Typically initialization is performed only once and as with the servlet init method, you generally initialize database connections, open files, and create lookup tables in the jspInit method.

> 3 - **Execution**

>> This phase of the JSP life cycle represents all interactions with requests until the JSP is destroyed. Whenever a browser requests a JSP and the page has been loaded and initialized, the JSP engine invokes the _jspService() method in the JSP. The _jspService() method takes an HttpServletRequest and an HttpServletResponse as its parameters as follows:

```java
void _jspService(HttpServletRequest request, 
                 HttpServletResponse response)
{
   // Service handling code...
}
```

>> The _jspService() method of a JSP is invoked once per request and is responsible for generating the response for that request and is also responsible for generating responses to all seven of the HTTP methods (GET, POST, DELETE etc.)

> 4 - **Cleanup**

>> The destruction phase of the JSP life cycle represents when a JSP is being removed from use by a container. The jspDestroy() method is the JSP equivalent of the destroy method for servlets. Override jspDestroy in order to perform any custom cleanup, such as releasing database connections or closing open files. The jspDestroy() method has the following form:

```java
public void jspDestroy()
{
   // Your cleanup code goes here.
}
```

### Scripting Elements (Syntax):

JSPs use several delimiters for scripting functions. The most basic is <% ... %>, which encloses a JSP scriptlet. A scriptlet is a fragment of Java code that is run when the user requests the page. Other common delimiters include <%= ... %> for expressions, where the scriptlet and delimiters are replaced with the result of evaluating the expression, and directives, denoted with <%@ ... %>.

```java
<%= expression %> <% scriptlets%> <%! declarations %> <%@ directive %> <%-- comment --%>
```

Java code is not required to be complete or self-contained within a single scriptlet block. It can straddle markup content, provided that the page as a whole is syntactically correct. For example, any Java if/for/while blocks opened in one scriptlet must be correctly closed in a later scriptlet for the page to successfully compile.

===
### JSP References:

[Oracle](http://docs.oracle.com/javaee/5/tutorial/doc/bnagy.html)

[JSP Tutorial](http://www.tutorialspoint.com/jsp/)

> [JSP Life Cycle](https://www.tutorialspoint.com/jsp/jsp_life_cycle.htm)

> [JSP Syntax](http://www.tutorialspoint.com/jsp/jsp_syntax.htm)

> [JSP Scriptlets](http://www.studytonight.com/jsp/jsp-scripting-element.php)

[JSP Wikipedia](https://en.wikipedia.org/wiki/JavaServer_Pages)