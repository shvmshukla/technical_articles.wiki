# PriorityQueue:-

See Where PriorityQueue fits in colletion framework-
 ![Collection Framework Hierarchy](https://github.com/shvmshukla/technical_articles/blob/master/Collection-framework-hierarchy.png)
_**As it is clear from the hierarchy, PriorityQueue is a class which implements Queue interface.**_

The elements of the priority queue are ordered according to their natural ordering, or by a Comparator provided at queue construction time, depending on which constructor is used.

The default PriorityQueue is implemented with Min-Heap, that is the top element is the minimum one in the heap.

In order to implement a max-heap, you can create your own Comparator:

`import java.util.Comparator;`

`public class MyComparator implements Comparator<Integer>`

`{`

    `public int compare( Integer x, Integer y )`

    `{`

        `return y - x;`

    `}`

`}`

So, you can create a min-heap and max-heap in the following way:

**_PriorityQueue minHeap=new PriorityQueue();    //min heap_**

**_PriorityQueue maxHeap=new PriorityQueue(size, new MyComparator()); //max heap_**
