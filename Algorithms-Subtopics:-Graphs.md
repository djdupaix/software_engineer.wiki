## Graphs

This draws from the Introduction to Algorithms text, Chapter 22, which begins to introduce Graphs Algorithms. This chapter discusses how graph problems pervade computer science, and algorithms for working with them are fundamental to the field. Hundreds of interesting computational problems are couched in terms of graphs. Consider how one can represent a graph in a computer and then discusses algorithms based on searching a graph using either breadth-first search or depth-first search. Chapter 22 gives two applications of depth-first search: topologically sorting a directed acyclic graph and decomposing a directed graph into its strongly connected components.

Searching a graph means systematically following the edges of the graph so as to visit the vertices of the graph. A graph-searching algorithm can discover much about the structure of a graph. Many algorithms begin by searching their input graph to obtain this structural information. Several other graph algorithms elaborate on basic graph searching. Techniques for searching a graph lie at the heart of the field of graph algorithms.

One can choose between two standard ways to represent a graph *G* = (*V*, *E*): as a collection of adjacency lists or as an adjacency matrix. Because the adjacency-list representation provides a compact way to represent **sparse** graphs—those for which |*E*| is much less than |*V*|<sup>2</sup>—it is usually the method of choice. One may prefer an adjacency-matrix representation, however, when the graph is **dense**—|*E*| is close to |*V*|<sup>2</sup>—or when we need to be able to tell quickly if there is an edge connecting two given vertices.

**Adjacency-list Representation**

Given a graph *G* = (*V*, *E*) consists of an array *Adj* of |*V*| lists, one for each vertex in *V*. For each *u* Ɛ *V*, the adjacency list *Adj*[*u*] contains all the vertices *v* such that there is an edge (*u*, *v*) Ɛ *E*. That is, *Adj*[*u*] consists of all the vertices adjacent to *u* in *G*. (Alternatively, it may contain pointers to these vertices.) Since the adjacency lists represent the edges of a graph, in pseudocode one treats the array *Adj* as an attribute of the graph, just as one treats the edge set *E*. This is why in pseudocode one sees notation such as *G*.*Adj*[*u*].

**Adjacency-matrix Representation**

Given a graph *G* = (*V*, *E*), one assumes that the vertices are numbered 1, 2,..., |*V*| in some arbitrary manner. Because it addresses every combination of vertices, the adjacency matrix of a graph requires *O*(*V*<sup>2</sup>) memory, independent of the number of edges in the graph.

Although the adjacency-list representation is asymptotically at least as space efficient as the adjacency-matrix representation, adjacency matrices are simpler, and so one may prefer them when graphs are reasonably small.

### Breadth-first search (BFS)

This is one of the simplest algorithms for searching a graph and the archetype for many important graph algorithms. Prim’s minimum-spanning tree algorithm and Dijkstra’s single-source shortest-paths algorithm use ideas similar to those in breadth-first search.



### Depth-first search (DFS) and topological sorting

===
### Graphs References

[Introduction to Algorithms](https://web.njit.edu/~wl256/download/cs610/Introduction-to-algorithm-3rdEdition.pdf)

===
### [Link to Algorithms](https://github.com/djdupaix/software_engineer/wiki/Algorithms)