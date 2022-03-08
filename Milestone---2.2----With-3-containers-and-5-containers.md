## Testing results of weather forecast service on 3 and 5 pods:  
#### 3 pods Summary

<img width="1158" alt="image" src="https://user-images.githubusercontent.com/58596028/156307166-a713e207-d3c5-47c4-aefe-0e74a738cd3a.png">

Summary:
| No of users  | Duration | Success rate | Comment |
| -- | -- | --- | ------------- | 
| 2500  | 10  | 23% | Application is unstable |
| 2708  | 100  | 96% | Application is stable |
| 5200  | 100  | 65% | Application was down for some time due to massive load |

Obs:
With 1 pod/replica in the weather forecasting service for 500 users, the error was 7% but with 2 pods now our application can handle up to 2700 users with a 4% error rate. This is a massive improvement in terms of fault tolerance.

#### 5 pods Summary
<img width="1153" alt="image" src="https://user-images.githubusercontent.com/58596028/156306962-f0672fad-9eaa-4436-b4a0-2cb1792e3d6f.png">

Summary:
| No of users  | Duration | Success rate | Comment |
| -- | -- | --- | ------------- | 
| 3000  | 10  | 33% | Application is unstable |
| 5746  | 100  | 98% | Application is stable |
| 7000  | 100  | 86% | Application was down for some time due to massive load but was relatively stable |

Obs:
Now with 5 replicas the availability of the application is improved and now it can handle up to 5700 users with an error rate of just 2%. Again this is a significant improvement of Load by adding one replica. 

***The advantage of using Kubernetes as a was that it takes care of restarting a particular pod if there is a crash and re-routes the requests to other available pods in the service.*** No manual intervention is needed. 

## Testing results of Plotting and Downloading service on 3 and 5 pods:  

### 3 pods

<img width="1161" alt="image" src="https://user-images.githubusercontent.com/58596028/156307404-50d74749-8347-44dd-96e6-478e6a188be0.png">
Summary:

| No of users  | Duration | Success rate | Comment |
| -- | -- | --- | ------------- | 
| 3000  | 100  | 100% | Application was stable for most of the time but became lagged a bit after a couple of minutes.  |
| 6000  | 100  | 77% | Application was down for some time due to massive load |

Obs: For 3000 users the application was stable but for 6000 users in 100 seconds the application became fairly unstable. 

### 5 pods

<img width="1152" alt="image" src="https://user-images.githubusercontent.com/58596028/156307454-a140516d-ccc5-46e7-9219-06da802540e2.png">


Summary:
| No of users  | Duration | Success rate | Comment |
| -- | -- | --- | ------------- | 
| 6000  | 100  | 95% | Application was stable most of the time |
|7000| 100 | 60% | Applications was down for some time due to massive load |

Obs: For 6000 users the application was stable performed better than 3 pods. 


## Weather Forecasting 3 pods Analysis
Summary:  
<img width="339" alt="image" src="https://user-images.githubusercontent.com/58596028/156299285-b3ce6ec3-7458-4644-9092-5ee5bb658c5a.png">

Stats:
<img width="991" alt="image" src="https://user-images.githubusercontent.com/58596028/156303536-6bfc0822-137e-48cd-a3d1-f4d952c628c5.png">


When did Failed Transactions occur?
<img width="797" alt="image" src="https://user-images.githubusercontent.com/58596028/156299426-d2fe20de-804e-47e4-a4b0-a894227ef5e2.png">

The application was able to handle load initially without any trouble. After a minute two pods were down and hence there was significant transactions that were lost during that time.

### 3 pods - 5200 users in 100 seconds
With an increased load to 3 pods, the failure rate of an HTTP request also increased. 

<img width="344" alt="image" src="https://user-images.githubusercontent.com/58596028/156299551-9539f8a9-3436-40fb-962e-3789777f181e.png">


<img width="1321" alt="image" src="https://user-images.githubusercontent.com/58596028/156303593-0a536740-064e-4599-94d4-334ecabc09c1.png">

Response rate:

<img width="806" alt="image" src="https://user-images.githubusercontent.com/58596028/156303153-d3c78433-f212-4395-8f2e-5add0e331df6.png">

Since there were many failures the response time for these transactions are increased. 

What services got down?
<img width="787" alt="image" src="https://user-images.githubusercontent.com/58596028/156299770-eb62b3fe-7b99-40c5-91ba-3e8ff5c6e947.png">

It can be clearly for a significant amount of time there were failed transactions. 

## Weather service 5 pods

With 5 pods the performance was improved, the number of requests the service can handle is now close to 5700 in 100 seconds.


<img width="312" alt="image" src="https://user-images.githubusercontent.com/58596028/156299983-df9f7804-2ed9-4a41-8cc7-58e4230fd406.png">

<img width="1004" alt="image" src="https://user-images.githubusercontent.com/58596028/156303749-b25abe92-3cd5-4268-8d84-f7d7f752127a.png">


<img width="1064" alt="image" src="https://user-images.githubusercontent.com/58596028/156303702-48567d6b-fd35-4523-b1a2-d88502e744e2.png">

<img width="762" alt="image" src="https://user-images.githubusercontent.com/58596028/156300062-cbd9ac88-e2cc-4514-b033-0d22e973ceb0.png">

There were not many failed transactions here.

## Weather service 5 pods 7000 users. 
<img width="344" alt="image" src="https://user-images.githubusercontent.com/58596028/156300132-00a2a179-33e5-4f31-9fb9-7214a400281f.png">

<img width="996" alt="image" src="https://user-images.githubusercontent.com/58596028/156303784-aca9e662-514e-4e03-9df5-29ae7024405a.png">

<img width="1048" alt="image" src="https://user-images.githubusercontent.com/58596028/156303858-43680ae2-a883-41b7-b469-4e6953fa0ad3.png">

With further increasing the load out of 7048 samples 978 samples are failed. 


***In conclusion, From 1 pod to 3 pods to 5 pods the fault-tolerant capacity of the machine improved. Especially with 1 pod where there is a single point of failure the service could not handle much load.***


## Plotting service - With 6000 unique requests. 

### With 3 pods
6000 users in 100 seconds:

<img width="347" alt="image" src="https://user-images.githubusercontent.com/58596028/156302330-4cd1c1dc-6a7c-4189-88af-28a9933a6228.png">

<img width="906" alt="image" src="https://user-images.githubusercontent.com/58596028/156302342-20590cbb-2860-4c8c-ae20-4c808d59ce75.png">

<img width="804" alt="image" src="https://user-images.githubusercontent.com/58596028/156302459-f6e1729e-6c92-4127-b353-e5f02bc26087.png">

### With 5 pods and 6000 users

<img width="354" alt="image" src="https://user-images.githubusercontent.com/58596028/156302536-7ef703a9-88e6-4987-8271-df4d5029f2ab.png">

<img width="903" alt="image" src="https://user-images.githubusercontent.com/58596028/156302548-bd6d7c10-9f78-46f7-8d3b-405fe2b3bf1e.png">

<img width="784" alt="image" src="https://user-images.githubusercontent.com/58596028/156302562-1f4bc1d0-db90-4b27-b76c-064a856d7422.png">

<img width="793" alt="image" src="https://user-images.githubusercontent.com/58596028/156302616-317bc165-561e-40f3-b479-010010a340ab.png">

The error rate for 6000 users improved when the pods are 5.

# Conclusion:
1. In all the cases increasing the number of pods improved the throughput of the application. 
2. Kubernetes eases out many things. It takes care of Routing, running pods, Service discovery, restarting failed pods, Load Balancer.


