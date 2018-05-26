# Doubt raised is as follows :+1: 

Bucket sort is a linear-time sort.

Why do we use insertion sort in it? We know that insertion sort takes O(n2) time. Why can we not use any linear sort inside it? As we see, when in each bucket we use insertion sort O(n2). How is bucket sort's total complexity O(n)? Why do we not use a O(nlogn) sort such as merge sort or quick sort?
##############################################################################################################

**Solution:-**
_**insertion sort takes O(n2) time.**_
That's not the whole story. For partially-sorted arrays, insertion sort performs well, it has linear time complexity.
An array where each entry is not far from its final position is a typical example of partially-sorted array. That's the case here for Bucket sort.

**_Note:-_Bucket sort with insertion sort in the buckets is only reasonable when we can expect that there will be only a few items in each bucket. When there are only a few items, insertion sort is fine._**