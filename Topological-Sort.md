## Definition

![](http://www.cis.syr.edu/courses/cis351/topsort.png)

A topological sort (sometimes abbreviated topsort or toposort) of a directed graph is a linear ordering of its vertices such that for every directed edge uv from vertex u to vertex v, u comes before v in the ordering. For instance, the vertices of the graph may represent tasks to be performed, and the edges may represent constraints that one task must be performed before another; in this application, a topological ordering is just a valid sequence for the tasks. A topological ordering is possible if and only if the graph has no directed cycles, that is, if it is a directed acyclic graph (DAG). Any DAG has at least one topological ordering, and algorithms are known for constructing a topological ordering of any DAG in linear time.

Source: [Wikipedia](http://en.wikipedia.org/wiki/Topological_sorting)

Code: https://github.com/felipernb/algorithms.js/blob/master/algorithms/graph/topological_sort.js

Test: https://github.com/felipernb/algorithms.js/blob/master/test/algorithms/graph/topological_sort.js