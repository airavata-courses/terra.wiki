Problem statement:

If there are lot of users requesting for the same information at the same time and this information is not yet computed/stored in the cache. Then for all the users the cache will be missed and all the users request go to the server at the same time. If the task is compute-intensive then this can overload the server unnecessarily. 

## Goal:
If 100 users are requesting the same thing at the same time. Compute the output only once for one user and use this output to all the users. 

## Approach:
Will using a cache server be enough?
Since all the requests are coming at the same time all the requests will have cache miss and all the requests will be routed to the server. 
If the requests are delayed by some time then using a cache will help. 

Locking:
Along with the cache system we will use a locking mechanism. When ever a request the user first needs to acquire the lock and then only can proceed. Two users cannot acquire the same lock at the same time. 

So, if there are 100 requests coming at the same time. The first request will acquire the lock and hits the server to do the compute intensive task. And all the remaining requests will be waiting for the lock to be released to proceed further. The lock will be released after the first request completes its work and updates the cache. The subsequent requests after acquiring the lock will look into the cache and return the value. 



