what is stability in sorting algorithms:

A sorting algorithm is said to be stable if two objects with equal keys appear in the same order in sorted output as they appear in the input array to be sorted. 

For more details click here 
[stability in sorting algorithms](https://www.geeksforgeeks.org/stability-in-sorting-algorithms/)

**Why stability is important in sorting algorithms:**

* There's a few reasons why stability can be important. One is that, if two records don't need to be swapped by swapping them you can cause a memory update, a page is marked dirty, and needs to be re-written to disk (or another slow medium).

* Stable sort will always return same solution (permutation) on same input. For instance [2,1,2] will be sorted using stable sort as permutation [2,1,3] (first is index 2, then index 1 then index 3 in sorted output) That mean that output is always shuffled same way. Other non stable, but still correct permutation is [2,3,1].
Quick sort is not stable sort and permutation differences among same elements depends on algorithm for picking pivot. Some implementations pick up at random and that can make quick sort yielding different permutations on same input using same algorithm. **_Stable sort algorithm is necessary deterministic._**

