# Result of java.util.Arrays.binarySearch() when input contains duplicates:

Arrays.binarySearch() Searches a range of the specified array of ints for the specified value using the binary search algorithm. **The range must be sorted (as by the sort(int[], int, int) method) prior to making this call. If it is not sorted, the results are undefined. If the range contains multiple elements with the specified value, there is no guarantee which one will be found.**

In this case you have to tailor the binary search according to your usage.
A question from leetcode:
https://leetcode.com/problems/search-for-a-range/

Given an array of integers nums sorted in ascending order, find the starting and ending position of a given target value.
Your algorithm's runtime complexity must be in the order of O(log n).

If the target is not found in the array, return [-1, -1].

Example 1:

Input: nums = [5,7,7,8,8,10], target = 8
Output: [3,4]
Example 2:

Input: nums = [5,7,7,8,8,10], target = 6
Output: [-1,-1]

Solution and note :- you can not use Arrays.binarySearch() directly, it will give you wrong results.
 
Now for complete solution https://github.com/mission-peace/interview/blob/master/src/com/interview/binarysearch/SearchForRange.java