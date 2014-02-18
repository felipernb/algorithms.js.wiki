# algorithms.js

Algorithms.js is a library that intends to put together JavaScript and basic Computer Science algorithms and data structures.

The intention is to blend academic concepts with the JavaScript bits of insanity, applying [Atwood's Law](http://www.codinghorror.com/blog/2007/07/the-principle-of-least-power.html) to CS101.

![](http://i2.kym-cdn.com/entries/icons/original/000/013/034/yeahsciencebitch.PNG)

Disclaimer: There can be bugs and incorrectness in the definitions and implementations of the algorithms contained in this package, use them at your own risk and feel free to report and contribute!

## Data Structures
```javascript
var DataStructures = require('algorithms.js').DataStructure;
```
* [Binary Search Tree](Binary-Search-Tree-(BST))
* [Heap](Heap)
* [Linked List](LinkedList)
* [Queue](Queue)
* [Stack](Stack)

## Algorithms

### Graphs
```javascript
var GraphAlgorithms = require('algorithms.js').Graph;
```
* [Topological Sort](TopologicalSort)

### Math
```javascript
var MathAlgorithms = require('algorithms.js').Math;
```
* [Fibonacci](Fibonacci)
* [Fisher-Yates](FisherYates)
* [Euclide's Algorithm - GCD](GCD)

### Search
```javascript
var SearchAlgorithms = require('algorithms.js').Search;
```
* [Binary search](BinarySearch)
* [Breadth-first search](BFS)
* [Depth-first search](DFS)

### Sorting
```javascript
var Sorting = require('algorithms.js').Sort;
```
* [Bubble Sort](BubbleSort)
* [Merge Sort](MergeSort)
* [Quicksort](Quicksort)

### Strings
```javascript
var StringAlgorithms = require('algorithms.js').String;
```
* [Edit distance](EditDistance)