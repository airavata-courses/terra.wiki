## Testing results of weather forecast service:  
### 3 pods

Summary:
| No of users  | Duration | Success rate | Comment |
| -- | -- | --- | ------------- | 
| 2708  | 100  | 5.47% | Application is stable |
| 5200  | 100  | 65% | Application was down for some time due to massive load |

### 5 pods
Summary:
| No of users  | Duration | Success rate | Comment |
| -- | -- | --- | ------------- | 
| 5746  | 100  | 2.25% | Application is stable |
| 7000  | 100  | 13.88% | Application was down for some time due to massive load but was relatively stable |

## Plotting:

### 3 pods
Summary:
| No of users  | Duration | Success rate | Comment |
| -- | -- | --- | ------------- | 
| 6000  | 100  | 28.47% | Application was down for some time due to massive load |
| 6000  | 100  | 5.23% | Application was stable in most of the time |

### 5 pods
Summary:
| No of users  | Duration | Success rate | Comment |
| -- | -- | --- | ------------- | 
| 6000  | 100  | 5.23% | Application was stable most of the time |
|10000| 100 | 10.2% | Applications was down for some time due to massive load |
 

##
Summary:  
<img width="339" alt="image" src="https://user-images.githubusercontent.com/58596028/156299285-b3ce6ec3-7458-4644-9092-5ee5bb658c5a.png">

Stats:
<img width="991" alt="image" src="https://user-images.githubusercontent.com/58596028/156303536-6bfc0822-137e-48cd-a3d1-f4d952c628c5.png">



Response Times:  
<img width="810" alt="image" src="https://user-images.githubusercontent.com/58596028/156299356-cc134bbc-1e16-42d3-bca6-e241e6574828.png">
When did Failed Transactions occur?
<img width="797" alt="image" src="https://user-images.githubusercontent.com/58596028/156299426-d2fe20de-804e-47e4-a4b0-a894227ef5e2.png">

### 3 pods - 5200 users in 100 seconds
<img width="344" alt="image" src="https://user-images.githubusercontent.com/58596028/156299551-9539f8a9-3436-40fb-962e-3789777f181e.png">

<img width="1321" alt="image" src="https://user-images.githubusercontent.com/58596028/156303593-0a536740-064e-4599-94d4-334ecabc09c1.png">


<img width="806" alt="image" src="https://user-images.githubusercontent.com/58596028/156303153-d3c78433-f212-4395-8f2e-5add0e331df6.png">

What services got down?
<img width="787" alt="image" src="https://user-images.githubusercontent.com/58596028/156299770-eb62b3fe-7b99-40c5-91ba-3e8ff5c6e947.png">


## Weather service 5 pods



<img width="312" alt="image" src="https://user-images.githubusercontent.com/58596028/156299983-df9f7804-2ed9-4a41-8cc7-58e4230fd406.png">

<img width="1004" alt="image" src="https://user-images.githubusercontent.com/58596028/156303749-b25abe92-3cd5-4268-8d84-f7d7f752127a.png">


<img width="1064" alt="image" src="https://user-images.githubusercontent.com/58596028/156303702-48567d6b-fd35-4523-b1a2-d88502e744e2.png">

<img width="762" alt="image" src="https://user-images.githubusercontent.com/58596028/156300062-cbd9ac88-e2cc-4514-b033-0d22e973ceb0.png">

## Weather service 5 pods 7000 users. 
<img width="344" alt="image" src="https://user-images.githubusercontent.com/58596028/156300132-00a2a179-33e5-4f31-9fb9-7214a400281f.png">

<img width="996" alt="image" src="https://user-images.githubusercontent.com/58596028/156303784-aca9e662-514e-4e03-9df5-29ae7024405a.png">

<img width="1048" alt="image" src="https://user-images.githubusercontent.com/58596028/156303858-43680ae2-a883-41b7-b469-4e6953fa0ad3.png">




## Plotting service - With 500 unique requests. 


Observation:
2 of the 3 pods crashed.


Consequently, the response time for the initial part of the requests are less than 500 ms and then the request time bumped up and the load increased on each pod. 

6000 users in 100 seconds
<img width="347" alt="image" src="https://user-images.githubusercontent.com/58596028/156302330-4cd1c1dc-6a7c-4189-88af-28a9933a6228.png">

<img width="906" alt="image" src="https://user-images.githubusercontent.com/58596028/156302342-20590cbb-2860-4c8c-ae20-4c808d59ce75.png">

<img width="804" alt="image" src="https://user-images.githubusercontent.com/58596028/156302459-f6e1729e-6c92-4127-b353-e5f02bc26087.png">

With 5 pods and 6000 users

<img width="354" alt="image" src="https://user-images.githubusercontent.com/58596028/156302536-7ef703a9-88e6-4987-8271-df4d5029f2ab.png">

<img width="903" alt="image" src="https://user-images.githubusercontent.com/58596028/156302548-bd6d7c10-9f78-46f7-8d3b-405fe2b3bf1e.png">

<img width="784" alt="image" src="https://user-images.githubusercontent.com/58596028/156302562-1f4bc1d0-db90-4b27-b76c-064a856d7422.png">

<img width="793" alt="image" src="https://user-images.githubusercontent.com/58596028/156302616-317bc165-561e-40f3-b479-010010a340ab.png">





