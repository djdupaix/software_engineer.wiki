## The Art of Dynamic Programming

This draws from the Introduction to Algorithms text, Chapter 15, which is part of the Advanced Design and Analysis Techniques. This chapter discusses how dynamic programming, like the divide-and-conquer method, solves problems by combining the solutions to subproblems. It is helpful when subproblems share subsubproblems.

Dynamic programming typically applies to optimization problems in which one makes a set of choices in order to arrive at an optimal solution. As one makes each choice, subproblems of the same form often arise. Dynamic programming
is effective when a given subproblem may arise from more than one partial set of choices; the key technique is to store the solution to each such subproblem in case it should reappear. Chapter 15 shows how this simple idea can sometimes transform exponential-time algorithms into polynomial-time algorithms. 

When developing a dynamic-programming algorithm, one follows a sequence of four steps:
1. Characterize the structure of an optimal solution.
2. Recursively define the value of an optimal solution.
3. Compute the value of an optimal solution, typically in a bottom-up fashion.
4. Construct an optimal solution from computed information.

### Rod-Cutting

This uses uses dynamic programming to determine where to cut hypothetical rods. The operation to cut has no cost and the primary factors are the appropriate length and the associated price at which the maximum revenue can be obtained. In other words, given a rod of length *n* inches and a table of prices *p<sub>i</sub>* for *i* = 1, 2,..., *n*, determine the maximum revenue *r<sub>n</sub>* obtainable by cutting up the rod and selling the pieces. Note that if the price *p<sub>n</sub>* for a rod of length *n* is large enough, an optimal solution may require no cutting at all.

### Memorization, subproblems, guessing and bottom-up

### Fibonacci and shortest paths

### Parent pointers

### Text justification and perfect-information blackjack

### String subproblems, psuedopolynomial time

### Parenthesization, edit distance, knapsack

### Two kinds of guessing

### Piano/guitar fingering, Tetris training and Super Mario Bros.

===
### Dynamic Programming References

[]()

===
### [Link to Algorithms](https://github.com/djdupaix/software_engineer/wiki/Algorithms)
### [Introduction to Algorithms](https://web.njit.edu/~wl256/download/cs610/Introduction-to-algorithm-3rdEdition.pdf)