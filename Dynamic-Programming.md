Shriram Krishnamurthi, Professor of Computer Science, Brown University
Answered Apr 26 · Upvoted by Jessica Su, CS PhD student at Stanford

_**In my opinion, dynamic programming is taught poorly. Dynamic programming is a more complicated version of memoization, and memoization is rarely ever taught. Basically, both are ways to avoid recomputation by remembering previous answers: i.e., a classic space-time trade-off (you use space to remember previous answers, and save time as a result).**_

***

Ashish Kedia, CS undergrad. Programming for 8 years and counting.
Answered Jan 27, 2016
***

***


I am relatively very weak at Dynamic Programming. Usually I am unable to break a problem into smaller sub-problems. However, once I notice the sub-problem pattern, I can implement it easily. I guess I didn't practice dynamic programming problems as much as I practiced other topics.

Even when I was an active competitive programmer, I used to leave DP problems for my other team-mates. TopCoder has a lot more DP problems than any other platform and TopCoder DP problems are actually very good.


Aashish Barnwal, Moderator at GeeksforGeeks
Updated Sat
***


During recursion, there may exist a case where same sub-problems are solved multiple times.
Consider the example of calculating nth fibonacci number.
fibo(n) = fibo(n-1) + fibo(n-2)
ffibo(n-1) = fibo(n-2) + fibo(n-3)
fibo(n-2) = fibo(n-3) + ffibo(n-4)
.................................
................................
................................
fibo(2) = fibo(1) + fibo(0)

In the first three steps, it can be clearly seen that fibo(n-3) is calculated twice. If one goes deeper into recursion, he/she may find repeating the same sub-problems again and again.

_**Benefit of DP over Recursion:**_
_**DP is a technique which uses a table to store the results of sub-problem so that if same sub-problem is encountered again in future, it could directly return the result instead of re-calculating it.**_

***

Bruce R. Miller, works at Google
Answered Feb 18, 2013 · Upvoted by Gayle Laakmann McDowell, Ex-Googler, Author of Cracking the Coding Interview
***

At work, at Google, I have never heard anyone refer to "dynamic programming".  Not in terms of interview questions.  Not in terms of actual work.  I have never heard the term "dynamic programming" uttered at Google.

That being said, I constantly hear conversations about using hash tables for caching values to avoid recomputing them.


***
**Is superiority in dynamic programming a necessity to do well in interviews with top software companies like Google, Facebook, etc.?**
Bruce R. Miller
Bruce R. Miller, works at Google
Answered Jul 29, 2015 · Upvoted by Marc Bodnick and Filipe Gonçalves, Site Reliability Engineer at Google (2015-present)
I'm doing well at Google, and I don't even know what Dynamic Programming is.

I do a lot of caching and memoization, however.

Look at your algorithm.  Are you calling a function with the exact same parameters multiple times?  Stick the result in a hashtable or something and look there first next time.

Fibonacci recursive: O(2^N)
f(n) = f(n-1) + f(n-2)

for f(10), think about how many times you wind up calling f(8), f(7), and so on.  Just store the result in a table and check for the answer there first.  The answer to f(3) is going to be the same no matter how many times you call it.

***
