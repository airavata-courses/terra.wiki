System Details:
All the below tests are tested on the local machine with a Memory limit of 4GB and CPU limit of 4. 

Starting Kubernetes and each service is scaled to one container:
<img width="1510" alt="image" src="https://user-images.githubusercontent.com/58596028/156053296-3bf10c9f-65c6-44c8-994c-ac24e8ed6c8b.png">
<img width="1665" alt="image" src="https://user-images.githubusercontent.com/58596028/156052342-fbe0fd81-6b27-4833-9d48-a8996e8ed18b.png">


## Testing results of weather forecast service:  
### 100 users rampup time 60 seconds.   
100 % Success rate. 
<img width="973" alt="image" src="https://user-images.githubusercontent.com/58596028/156236105-7638c787-c521-425a-b364-9c9052dd5600.png">  

Response Time Graph:  
<img width="798" alt="image" src="https://user-images.githubusercontent.com/58596028/156235795-71834471-d52b-42d6-a37f-94c93c7ff97b.png">  

The average response time for 100 users is 371.03ms. 

### 500 users rampup time 60 seconds.
Summary. 
<img width="563" alt="image" src="https://user-images.githubusercontent.com/58596028/156237916-133fdb0d-ac92-47b6-a4a5-a5e9ef183c26.png">

Statistics:  
<img width="1142" alt="image" src="https://user-images.githubusercontent.com/58596028/156237891-22e254e3-c055-4928-b43a-b445402146cb.png">

Response Time:
<img width="927" alt="image" src="https://user-images.githubusercontent.com/58596028/156238544-93d95263-b2f5-4798-a8f6-0efa7c152abf.png">

With this load, the weather forecasting service started to crash. Out of 500 users  -> 36 users faced this issue. 


### 1000 users rampup time 60 seconds.
Summary:  
<img width="300" alt="image" src="https://user-images.githubusercontent.com/58596028/156237144-a78b9201-7e9d-41bb-bc25-206b5123a906.png">

Statistics:  
<img width="1156" alt="image" src="https://user-images.githubusercontent.com/58596028/156237129-85a9d38a-b4fa-4fe5-aced-91d328fa51f7.png">

Response Time:  
<img width="922" alt="image" src="https://user-images.githubusercontent.com/58596028/156237592-b8756b13-65ba-4f48-86e9-1b275550b473.png">

Total Transactions:  Pass vs Fail    
<img width="931" alt="image" src="https://user-images.githubusercontent.com/58596028/156237510-a1df9cd0-f526-4be7-8954-5e0acbcd5f4f.png">


Plotting Service:

100 users 10 seconds.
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


### 3000 users in 500 seconds:
Response over time:  
<img width="977" alt="image" src="https://user-images.githubusercontent.com/58596028/156249566-e63f72ab-2b2f-4ba0-8e87-cd8771e2747b.png">













