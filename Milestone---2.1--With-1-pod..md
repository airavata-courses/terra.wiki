System Details:
<b> All the below tests are tested on the local machine with a Memory limit of 2GB and 2 CPUs. 

Starting Kubernetes and each service is scaled to one container:
<img width="1510" alt="image" src="https://user-images.githubusercontent.com/58596028/156053296-3bf10c9f-65c6-44c8-994c-ac24e8ed6c8b.png">
<img width="1665" alt="image" src="https://user-images.githubusercontent.com/58596028/156052342-fbe0fd81-6b27-4833-9d48-a8996e8ed18b.png">


## Testing results of weather forecast service:  
Summary:
| No of users  | Duration | Success rate | Comment |
| -- | -- | --- | ------------- | 
| 100  | 10  | 100% | Application is stable |
| 500  | 10  | 20% | Application was down |
| 100  | 60  | 100% | Application is stable |
| 500  | 60  | 93% | Application became unresponsive for few seconds |
| 1000 | 60 | 61% | Application was down for some time due to massive load | 

We are using a third-party API(Open Weather API) internally for forecasting certain weather data. Since we are using the basic (unpaid) version in our application the results depend on the responsiveness of the external API. 
**The weather forecasting service with just one pod/replica was successfully able to handle 100 users in 60 seconds.** 

### Detailed Analysis: 

### 100 users rampup time 60 seconds.   
100 % Success rate.   
<img width="973" alt="image" src="https://user-images.githubusercontent.com/58596028/156236105-7638c787-c521-425a-b364-9c9052dd5600.png">  

Response Time Graph:  
<img width="798" alt="image" src="https://user-images.githubusercontent.com/58596028/156235795-71834471-d52b-42d6-a37f-94c93c7ff97b.png">  

With 100 users in 60 seconds there are no failures. 

***

### 500 users rampup time 60 seconds.
Summary.   
<img width="563" alt="image" src="https://user-images.githubusercontent.com/58596028/156237916-133fdb0d-ac92-47b6-a4a5-a5e9ef183c26.png">

Statistics:   
<img width="1142" alt="image" src="https://user-images.githubusercontent.com/58596028/156237891-22e254e3-c055-4928-b43a-b445402146cb.png">

Response Time:  
<img width="927" alt="image" src="https://user-images.githubusercontent.com/58596028/156238544-93d95263-b2f5-4798-a8f6-0efa7c152abf.png">

With this load, the weather forecasting service started to crash. Out of 500 users  -> 36 users faced this issue. 

***


### 1000 users rampup time 60 seconds.
Summary:  
<img width="500" alt="image" src="https://user-images.githubusercontent.com/58596028/156237144-a78b9201-7e9d-41bb-bc25-206b5123a906.png">

Statistics:  
<img width="1156" alt="image" src="https://user-images.githubusercontent.com/58596028/156237129-85a9d38a-b4fa-4fe5-aced-91d328fa51f7.png">

Response Time:  
<img width="922" alt="image" src="https://user-images.githubusercontent.com/58596028/156237592-b8756b13-65ba-4f48-86e9-1b275550b473.png">

Total Transactions:  Pass vs Fail    
<img width="931" alt="image" src="https://user-images.githubusercontent.com/58596028/156237510-a1df9cd0-f526-4be7-8954-5e0acbcd5f4f.png">

With 1000 users in 60 seconds the weather forecasting service was down several times and consequently, the response times for certain users increased. 

***

## Plotting Service:

## Testing results of Plotting and download service:  
Summary:
| No of users  | Duration | Success rate | Comment |
| -- | -- | --- | ------------- | 
| 100  | 10  | 100% | Application is stable |
| 1000  | 10  | 74% | Application became unresponsive for few seconds |
| 1000  | 100  | 100% | Application is stable but became bit laggy |
| 3000 | 100 | 61% | Application was down frequently at intermittent intervals for some time due to massive load | 

Note: The reason the response times is better and sometimes less than 1-10 seconds is because of the local cache. Every time an image is processed we are storing the information of the metadata (start_date, end_date, station ) with the accessible public URL for the plot. Hence only the initial requests take time and for the subsequent requests on the same data, it is fetched directly from the local database without performing the memory intensive plotting again. 


### 100 users 10 seconds.
<img width="933" alt="image" src="https://user-images.githubusercontent.com/58596028/156241204-8b68dafa-b33b-4404-8196-186cc1f9bb52.png">

Success rate - 100%  
Response Time:  
<img width="618" alt="image" src="https://user-images.githubusercontent.com/58596028/156241669-28897d89-bbb5-47c3-ae61-206d1714a175.png">

### 1000 users in 10 Seconds:

Requests Summary:
<img width="579" alt="image" src="https://user-images.githubusercontent.com/58596028/156242213-92c2706c-878e-4d7a-8a15-7b0eea59b054.png">

Transactions per Seconds:  
<img width="982" alt="image" src="https://user-images.githubusercontent.com/58596028/156241806-2cf25609-ff2b-44b3-9ff9-b2153b8b27a1.png">

Statistics:  
<img width="1207" alt="image" src="https://user-images.githubusercontent.com/58596028/156242155-218a14d9-b2a9-4108-8a02-28f7122c5378.png">

### 1000 users in 100 seconds:
Statistics:
<img width="1212" alt="image" src="https://user-images.githubusercontent.com/58596028/156247991-55fc2705-a453-4671-b8f4-747e1390fbe6.png">
Response Times:
<img width="985" alt="image" src="https://user-images.githubusercontent.com/58596028/156248035-30940af5-b36b-4fae-9408-f7d58aba3260.png">

Obs: 1000 users in 10 seconds is a massive load for a 2 GB machine with 2 cpus to handle lot of memory intensive tasks. But with 1000 users in 100 seconds was performing well with out any errors as the Transactions/second are reduced by a factor of 10. 

### 3000 users in 100 seconds:
Response over time:  
<img width="977" alt="image" src="https://user-images.githubusercontent.com/58596028/156249566-e63f72ab-2b2f-4ba0-8e87-cd8771e2747b.png">

This is an interesting graph, this is similar to the one in the lecture on the Zookeeper (cluster of 5 zookeeper servers with manually injected failures).
Here as the load increased gradually the Kubernetes pod got crashed and was restarted. Once the pod was restarted the application became stable for some time and eventually faced the same load issue again. 


### Conclusion:
* Spike testing is performed on the plotting and data retrieval service by using smaller ramp up times. Huge number of requests are sent in just 10 seconds. As we seen above the maximum number of users the application was able to handle in 10 seconds were nearly 100-150.
* Load testing is performed on the plotting and data retrieval service with increasing load. We tested with 100, 500 and up to 5k concurrent users. The plotting service was able to handle 1000 users in 100 seconds where as the weather forecast service was able to handle 100 users in 60 seconds.
* With one pod the results are not that great as the pod crashes all the incoming requests are lost until the pod comes back alive. 









