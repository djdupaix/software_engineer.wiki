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

**Recursive Top-down Implementation Problem**

The following procedure implements a straightforward, top-down, recursive equation:

```python
CUT-ROD(p, n)
1 if n == 0
2     return 0
3 q = -∞
4 for i = 1 to n
5     q = max(q, p[i] + CUT-ROD(p, n - i))
6 return q
```
Procedure CUT-ROD takes as input an array *p*[1,...,*n*] of prices and an integer *n*, and it returns the maximum revenue possible for a rod of length *n*. If *n* = 0, no revenue is possible, and so CUT-ROD returns 0 in line 2. Line 3 initializes the maximum revenue *q* to -∞, so that the **for** loop in lines 4–5 correctly computes *q* = max<sub>1≤*i*≤*n*</sub>(*p<sub>i</sub>* + CUT-ROD(*p*, *n* - *i*)); line 6 then returns this value. A simple induction on *n* proves that this answer is equal to the desired answer *r<sub>n</sub>*.

Unfortunately this code is inefficient and cannot scale since CUT-ROD calls itself recursively over and over again with the same parameter values. In other words, it solves the same subproblems repeatedly.

**Using Dynamic Programming for Optimal Rod Cutting**

Now consider how to convert CUT-ROD into an efficient algorithm, using dynamic programming.

Having observed that a naive recursive solution is inefficient because it solves the same subproblems repeatedly, one arranges for each subproblem to be solved only once, saving its solution. If one needs to refer to this subproblem’s solution again later, one can just look it up, rather than recompute it. Dynamic programming thus uses additional memory
to save computation time; it serves an example of a time-memory trade-off. The savings may be dramatic: an exponential-time solution may be transformed into a polynomial-time solution. A dynamic-programming approach runs in polynomial
time when the number of distinct subproblems involved is polynomial in the input size and one can solve each such subproblem in polynomial time.

There are usually two equivalent ways to implement a dynamic-programming approach. Consider both of them with the rod-cutting example.

The first approach is top-down with memoization. In this approach, one writes the procedure recursively in a natural manner, but modified to save the result of each subproblem (usually in an array or hash table). The procedure now first checks to see whether it has previously solved this subproblem. If so, it returns the saved value, saving further computation at this level; if not, the procedure computes the value in the usual manner. One says that the recursive procedure has been memoized; it “remembers” what results it has computed previously.

The second approach is the bottom-up method. This approach typically depends on some natural notion of the “size” of a subproblem, such that solving any particular subproblem depends only on solving “smaller” subproblems. One sorts the
subproblems by size and solve them in size order, smallest first. When solving a particular subproblem, one has already solved all of the smaller subproblems its solution depends upon, and one has saved their solutions. One solves each subproblem only once, and when one first sees it, one has already solved all of its prerequisite subproblems.

These two approaches yield algorithms with the same asymptotic running time, except in unusual circumstances where the top-down approach does not actually recurse to examine all possible subproblems. The bottom-up approach often has
much better constant factors, since it has less overhead for procedure calls.

### Memoization

Here is the the pseudocode for the top-down CUT-ROD procedure, with memoization added:

```python
MEMOIZED-CUT-ROD(p, n)
1 let r[0,...,n] be a new array
2 for i = 0 to n
3     r[i] = -∞
4 return MEMOIZED-CUT-ROD-AUX(p, n, r)

MEMOIZED-CUT-ROD-AUX(p, n, r)
1 if r[n] ≥ 0
2     return r[n]
3 if n == 0
4     q = 0
5 else q = -∞
6     for i = 1 to n
7         q = max(q, p[i] + MEMOIZED-CUT-ROD-AUX(p, n - i, r))
8 r[n] = q
9 return q
```

Here, the main procedure MEMOIZED-CUT-ROD initializes a new auxiliary array *r*[0..*n*] with the value -∞, a convenient choice with which to denote “unknown.” (Known revenue values are always nonnegative.) It then calls its helper routine, MEMOIZED-CUT-ROD-AUX.

The procedure MEMOIZED-CUT-ROD-AUX is just the memoized version of our previous procedure, CUT-ROD. It first checks in line 1 to see whether the desired value is already known and, if it is, then line 2 returns it. Otherwise, lines 3–7
compute the desired value q in the usual manner, line 8 saves it in *r*[*n*], and line 9 returns it.

### Bottom-Up

The bottom-up version is even simpler:

```python
BOTTOM-UP-CUT-ROD(p, n)
1 let r[0..n] be a new array
2 r[0] = 0
3 for j = 1 to n
4     q = -∞
5     for i = 1 to j
6         q = max(q, p[i] + r[j - i])
7     r[j] = q
8 return r[n]
```

For the bottom-up dynamic-programming approach, BOTTOM-UP-CUT-ROD uses the natural ordering of the subproblems: a problem of size *i* is “smaller” than a subproblem of size *j* if *i*<*j* . Thus, the procedure solves subproblems of sizes *j* = 0, 1,..., *n*, in that order.

Line 1 of procedure BOTTOM-UP-CUT-ROD creates a new array r[0..*n*] in which to save the results of the subproblems, and line 2 initializes *r*[0] to 0, since a rod of length 0 earns no revenue. Lines 3–6 solve each subproblem of size *j*, for *j* = 1, 2,..., *n*, in order of increasing size. The approach used to solve a problem of a particular size *j* is the same as that used by CUT-ROD, except that line 6 now directly references array entry *r*[*j* - *i*] instead of making a recursive call to solve the subproblem of size *j* - *i*. Line 7 saves in *r*[*j*] the solution to the subproblem of size *j*. Finally, line 8 returns *r*[*n*], which equals the optimal value *r<sub>n</sub>*.

### Fibonacci and shortest paths

The Fibonacci numbers are defined by the following recurrence:

*F*<sub>0</sub> = 0;  
*F*<sub>1</sub> = 1;  
*F<sub>i</sub>* = *F<sub>i*-1</sub> + *F<sub>i*-2</sub> for i ≥ 2;  

Thus, each Fibonacci number is the sum of the two previous ones, yielding the sequence  

0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55,...  

Fibonacci numbers are related to the golden ratio *Ф* and to its conjugate *Ф*^, which are the two roots of the equation  

x<sup>2</sup> = x + 1

**Fibonacci Challenge**

Give an *O*(*n*)-time dynamic-programming algorithm to compute the *n*th Fibonacci number. Draw the subproblem graph. How many vertices and edges are in the graph?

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