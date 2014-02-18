## Definition

![](http://upload.wikimedia.org/wikipedia/commons/thumb/5/52/Data_Queue.svg/350px-Data_Queue.svg.png)

In computer science, a queue is a particular kind of abstract data type or collection in which the entities in the collection are kept in order and the principal (or only) operations on the collection are the addition of entities to the rear terminal position, known as enqueue, and removal of entities from the front terminal position, known as dequeue. This makes the queue a First-In-First-Out (FIFO) data structure. In a FIFO data structure, the first element added to the queue will be the first one to be removed. This is equivalent to the requirement that once a new element is added, all elements that were added before have to be removed before the new element can be removed. Often a peek or front operation is also entered, returning the value of the front element without dequeuing it. A queue is an example of a linear data structure, or more abstractly a sequential collection.

Source: [Wikipedia](http://en.wikipedia.org/wiki/Queue_(abstract_data_type))

Code: https://github.com/felipernb/algorithms.js/blob/master/data_structures/queue.js

Test: https://github.com/felipernb/algorithms.js/blob/master/test/data_structures/queue.js

## Usage

### Import
```javascript
var Queue = require('algorithms').DataStructure.Queue;
```

### Initialization
```javascript
var q = new Queue();
```

### Queue.prototype.push(e)
Pushes an element to the back of the queue (O(1))
```javascript
var q = new Queue();
q.push(1); // (1)<front
q.push(2); // (2)->(1)<front
q.push(3); // (3)->(2)->(1)<front
```

### Queue.prototype.pop()
Pops an element from the front of the queue (O(1))
```javascript
var q = new Queue();
q.push(1); // (1)<front
q.push(2); // (2)->(1)<front
q.push(3); // (3)->(2)->(1)<front
q.pop(); // 1
q.pop(); // 2
q.pop(); //3
```

### Queue.prototype.peek()
Returns the element from the front of the queue, without removing it (O(1))
```javascript
var q = new Queue();
q.push(1); // (1)<front
q.push(2); // (2)->(1)<front
q.push(3); // (3)->(2)->(1)<front
q.peek(); // 1
q.peek(); // 1
q.pop(); // 1
q.peek(); // 2
```