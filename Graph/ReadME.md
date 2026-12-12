How do we represent a Graph in Java?
There are multiple ways to represent graphs, but two common approaches are:
1. Adjacency Matrix
2. Adjacency List
3. Its adjacency matrix is:


Let's break it down.
           	Vertex 0	Vertex 1	Vertex 2
Vertex 0	    0	            1    	1
Vertex 1	    1           	0	    1
Vertex 2	    1           	1	    0

Here's how to read it:
- matrix[0][1] = 1 means vertex 0 is connected to vertex 1.
- matrix[0][2] = 1 means vertex 0 is connected to vertex 2.
- matrix[1][2] = 1 means vertex 1 is connected to vertex 2.
And:
- 1 means an edge exists.
- 0 means no edge exists.

  matrix.length       // 3 rows
matrix[0].length    // 3 columns
