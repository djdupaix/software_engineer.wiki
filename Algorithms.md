## Algorithms

Algorithmic thinking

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

Document distance

### [Sorting and Trees]

Insertion sort and merge sort

Heaps and heap sort

Binary search trees and BST sort

AVL trees and AVL sort

Counting sort, radix sort, lower bounds for sorting and searching

### [Hashing]

Hashing with chaining

Table doubling and Karp-Rabin

Open addressing and cryptographic hashing

### [Numerics]

Integer arithmetic and Karatsuba multiplication

Square roots and Newton's method

### [Graphs]

Breadth-first search (BFS)

Depth-first search (DFS) and topological sorting

### [Shortest Paths]

Single-source shortest paths problem

Dijkstra

Bellman-Ford

Speeding up Dijkstra

### [Dynamic Programming]

Memoization, subproblems, guessing and bottom-up

Fibonacci and shortest paths

Parent pointers

Text justification and perfect-information blackjack

String subproblems, psuedopolynomial time

Parenthesization, edit distance, knapsack

Two kinds of guessing;

Piano/guitar fingering, Tetris training and Super Mario Bros.

===
### Algorithm References

[MIT - Introduction to Algorithms](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-006-introduction-to-algorithms-fall-2011/readings/)
