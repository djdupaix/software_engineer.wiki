## The Art of Al-Khwārizmī and Algorithmic Thinking

The term describes a self-contained step-by-step set of operations to be performed and comes from a Persian mathematician and scholar in the House of Wisdom in Baghdad. In the 12th century, Latin translations of his work on the Indian numerals introduced the decimal positional number system to the Western world. Al-Khwārizmī's *"The Compendious Book on Calculation by Completion and Balancing"* presented the first systematic solution of linear and quadratic equations in Arabic.

Algorithmic thinking is a way of getting to a solution through the clear definition of the steps needed. Rather than coming up with a single answer to a problem, algorithms are instructions or rules that if followed precisely (whether by a person or a computer) leads to answers to both the original and similar problems. The power of algorithmic thinking is that it allows solutions to be automated.

[Big O notation](https://rob-bell.net/2009/06/a-beginners-guide-to-big-o-notation/) is used to describe the performance or complexity of an algorithm. Big O specifically describes the worst-case scenario, and can be used to describe the execution time required or the space used (e.g. in memory or on disk) by an algorithm.

### Peak finding

### Models of computation

### Python cost model

Python is a high-level programming language, with many powerful primitives. Analyzing the running time of a Python program requires an understanding of the cost of the various Python primitives.

For example, in Python, you can write:

```Python
L = L1 + L2
```

where L, L1, and L2 are lists; the given statement computes L as the concatenation of the two input lists L1 and L2. The running time of this statement will depend on the lengths of lists L1 and L2. (The running time is more-or-less proportional to the sum of those two lengths.)

Our goal in this section is to review various Python primitive operations, and to determine bounds and/or estimates on their running times. Our approach will involve both a review of the relevant Python implementation code, and also some experimentation (analysis of actual running times and interpolating a nice curve through the resulting data points).

Python Running Time Experiments and Discussion
The running times for various-sized inputs were measured, and then a least-squares fit was used to find the coefficient for the high-order term in the running time. (Which term is high-order was determined by some experimentation; it could have been automated...)

The least-squares fit was designed to minimize the sum of squares of relative error, using scipy.optimize.leastsq.

(Earlier version of this program worked with more than the high-order term; they also found coefficients for lower-order terms. But the interpolation routines tended to be poor at distinguishing n and n lg n. Also, it was judged to be more interesting to work with relative error than with absolute error. Finally, it seemed that looking at only the high-order term, and studying only the relative error, seemed simplest.)

### Document distance

===
### Algorithms Subtopics:

### [Sorting and Trees](https://github.com/djdupaix/software_engineer/wiki/Algorithms-Subtopics:-Sorting-and-Trees)

### [Hashing](https://github.com/djdupaix/software_engineer/wiki/Algorithms-Subtopics:-Hashing)

### [Numerics](https://github.com/djdupaix/software_engineer/wiki/Algorithms-Subtopics:-Numerics)

### [Graphs](https://github.com/djdupaix/software_engineer/wiki/Algorithms-Subtopics:-Graphs)

### [Shortest Paths](https://github.com/djdupaix/software_engineer/wiki/Algorithms-Subtopics:-Shortest-Paths)

### [Dynamic Programming](https://github.com/djdupaix/software_engineer/wiki/Algorithms-Subtopics:-Dynamic-Programming)

===
### Algorithm References

[MIT - Introduction to Algorithms](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-006-introduction-to-algorithms-fall-2011/readings/)

[Wikipedia - Algorithm](https://en.wikipedia.org/wiki/Algorithm)

[Wikipedia - Muhammad ibn Musa al-Khwarizmi](https://en.wikipedia.org/wiki/Muhammad_ibn_Musa_al-Khwarizmi)

[Teaching London Computing - Algorithmic Thinking](https://teachinglondoncomputing.org/resources/developing-computational-thinking/algorithmic-thinking/)