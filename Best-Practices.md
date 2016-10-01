## Agile Developer Best Practices

The intent of this material is to help programmers and the code itself become more agile. The smaller cycles of agile programming appear to some as less rigorous, but the effectiveness comes from the application of these practices with great discipline. This in turn leads to extensible, low-defect code with the simplest robust design that will work for the features currently implemented. It is well-factored and well-protected by unit tests.

### Core Agile Software Programming Best Practices:

> **Test-Driven Development (TDD)**

>> A special case of test-first programming that adds the element of continuous design . With TDD, the system design is not constrained by a paper design document. Instead this allows the process of writing tests and production code to steer the design along the way. Every few minutes, the code is refactored to simplify and clarify. If there is a clearer, cleaner method, class, or entire object model, refactor in that direction, protected the entire time by a solid suite of unit tests.

> **Rigorous & Regular Refactoring**

>> This is the process of clarifying and simplifying the design of existing code, without changing its behavior. Agile teams are maintaining and extending their code a lot from iteration to iteration, and without continuous refactoring, this is hard to do. This is because un-refactored code tends to rot. Rot takes several forms: unhealthy dependencies between classes or packages, bad allocation of class responsibilities, way too many responsibilities per method or class, duplicate code, and many other varieties of confusion and clutter.

> **Continuous Integration (CI)**

>> One popular CI rule states that programmers never leave anything unintegrated at the end of the day. The build should never spend the night in a broken state. This imposes some task planning discipline on programming teams. Furthermore, if the team’s rule is that whoever breaks the build at check-in has to fix it again, there is a natural incentive to check code in frequently during the day.

> **Simple Design**

>> To paraphrase the poet Wallace Stevens, “the art of what suffices.” It means coding for today’s specified requirements. It means doing more with less, even if this is goes against our natural inclination. The truth about design complexity of all kinds is that we often find that the extra abstractions or technologies do not become wings that free us, but instead shackles that bind us.

> **Pair Programming**

>> Pairing involves having two programmers working at a single workstation. One programmer “drives,” operating the keyboard, while the other “navigates,” watching, learning, asking, talking, and making suggestions. In theory, the driver focuses on the code at hand: the syntax, semantics, and algorithm. The navigator focuses less on that, and more on a level of abstraction higher: the test they are trying to get to pass, the technical task to be delivered next, the time elapsed since all the tests were run, the time elapsed since the last repository commit, and the quality of the overall design. The theory is that pairing results in better designs, fewer bugs, and much better spread of knowledge across a development team, and therefore more functionality per unit time, measured over the long term.

> **Common Codebase**

>> This reduces management’s overall vulnerability to staff turnover, and makes it easier to deploy staff. If everybody more or less knows what is going on in all of the codebase, then you have more flexibility when figuring out who will do what in the next iteration. And if someone leaves the team, it is much less of a crisis; other team members can fill the gap pretty straightforwardly.

> **A Single Agile Coding Standard**

>> If programmers all adhere to a single agile coding standard (including everything from tabs vs. spaces and curly bracket placement to naming conventions for things like classes, methods, and interfaces), everything just works better. It’s easier to maintain and extend code, to refactor it, and to reconcile integration conflicts, if a common standard is applied consistently throughout. The standard itself matters much less than adherence to it. 

> **Collaborative Workspace**

>> A common “war-room” style work area. When people can talk to each other at exactly the point when they need to, problems get solved faster, and get solved better. When really big problems arise, the best minds in the group are right there, available to brainstorm and throw big ideas at it together. Those who have given it a good-faith attempt typically report substantial benefits. Team cohesion, camaraderie, ambient trust and respect, listening skills, and other measures of social health all improve.

### Best Practices References

[Agile Programming](https://www.versionone.com/agile-101/agile-software-programming-best-practices/)

[Developer's Best Practices](https://www.tutorialspoint.com/developers_best_practices/index.htm)