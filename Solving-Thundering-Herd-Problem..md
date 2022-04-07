Thundering Herd:
How do you handle a lot of concurrent requests on your server?

Simple Solutions:
* Local caching.
* Auto Scaling.

We implemented both these solutions for the data retrieval service.

## Problem 
If there are concurrent requests at the same time. Many requests read an empty value from the cache and subsequently try to load it from the server. The result is unnecessary server load as all readers simultaneously execute the same compute intensive task.

If there are a lot of users requesting the same information at the same time and this information is not yet computed/stored in the cache. Then for all the users the cache will be missed and all the users request go to the server at the same time. If the task is compute-intensive then this can overload the server unnecessarily. 

So, local caching and Autoscaling will not help in this scenario.

## Goal:
We need to block all requests that are simultaneously requesting a particular value and let one and only one request through to the server. Once that request has populated the cache, the other threads will be allowed to read the cached value.


## Approach:
Will using a cache server be enough?
Since all the requests are coming at the same time all the requests will have cache miss and all the requests will be routed to the server. So, just having a cache is not enough.

Solution:
Locking:
Along with the cache system we will use a locking mechanism. Whenever a request comes, the request first needs to acquire the lock and then only can proceed. Two users cannot acquire the same lock at the same time. 

So, if there are 100 requests coming at the same time. The first request will acquire the lock and hits the server to do the compute intensive task. And all the remaining requests will be waiting for the lock to be released to proceed further. The lock will be released after the first request completes its work and updates the cache. The subsequent requests after acquiring the lock will look into the cache and return the value. 

## Implementation and Pseudo code:
We used Redis Cache. A single Redis server will be available inside the Kubernetes cluster for storing the key-value pairs.

Steps:
1. Create a unique key based on search params. 
2. Create a lock with this name. 
3. Wait till the lock is acquired.   
    - check in the cache for the key. (While we are waiting there can be other process who might have updated the cache with the same key). 
    - If key not available do the work. 
    - Update the key.

```python
r = redis.Redis(host='my-redis')


redis-key = f"radar-{start-date} - {end-date} - {station}"
if r.get(redis-key) == None:
    # create a redis lock on this key
    lock = redis.lock(r, name=redis-key)
    # Acquire the lock
    out = lock.acquire(blocking=True)
    if out == True:
        # Need to double check again, if the current process was waiting for the lock and the other process has completed the work
        # And put that in the queue
        if r.get(url) == None:
            output = do_work()
            r.set(url, output)
        lock.release()
```

If there are 10 concurrent requests at the same time with same params. Only the first one will be able to access the server and the other will wait for lock to be available. 

We implemented this for the RADAR service, you can see the implementation in this [file](https://github.com/airavata-courses/terra/blob/redis-cache/api-gateway/main.py#L67)

Testing:
We did a simple load testing of 5 users requesting the same thing concurrently:
<img width="1259" alt="image" src="https://user-images.githubusercontent.com/58596028/162126392-be35961e-1cc6-4ee9-97b5-0043b2f03d0d.png">

Output:

<img width="1642" alt="image" src="https://user-images.githubusercontent.com/58596028/162126217-8b411207-b47a-4859-a55d-8f6b177ef65f.png">

Observations:
* The first request was able to get the lock instantaneously and hit the backend API. The subsequent requests are waiting for the lock to be released. They were waiting for more than 20 seconds. 
* The first request updates the item in cache and releases the lock.
* Subsequent items after acquiring the lock just retrieve the item in the cache. 

In the above operation only one request went to the server. All the other requests are waiting for it to complete. To avoid any deadlocks and single point of failure we added timeouts for the time taken for acquiring the lock, and time a lock can be with one request. 


