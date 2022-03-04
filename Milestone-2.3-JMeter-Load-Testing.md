The APIs were hosted in a local machine and monitored for the different loads by users. Below is the summary(users wise):
# 5 users
Just to start with, initially while testing, we had created 5 users. Attached is the performance of the application from different views.
## Request Summary
![](https://user-images.githubusercontent.com/88348124/156461825-f91dc208-9012-45f2-bb97-67260e426633.png) <br>
The application performed well. It was able to provide responses to each of the services requested, in time.
## Response Time
![](https://user-images.githubusercontent.com/88348124/156461856-219e041f-044e-4fdc-a878-078457319b58.png)
Out of the 30 requests performed, 29 had a response time of less than 500ms. Just 1 request(User Log service) had a response time of less than 1500ms.
## Statistics
![](https://user-images.githubusercontent.com/88348124/156461871-e4b70192-08e1-4166-8a0f-f065d4965bf4.png)
As we could see, user registration-local performed well. It had a response time of 3ms while the User History Log performed poorly. It had a response time of 544ms.

# 1K Users
We continued to test the application for 50, 100, 500 users. The services started failing from 10 users. We continued to test our application for 1k to 5k users. The results from these two groups of users were distinguishable.

## Request Summary
![Summary_5k_Users](https://user-images.githubusercontent.com/88348124/156464755-929f1911-9671-4a7a-9e42-0e759b7b942b.png) <br>
As we could see from the above figure, a few backend services failed to provide the response. 

## Response Time
![Response_Times_5k_Users](https://user-images.githubusercontent.com/88348124/156464888-b98d31e9-f6db-4ff0-8c9a-b9b6a739ad33.png)
The responses of all the services were high as time passed by. The User Session Log and User History log took longer to respond and some of them eventually failed.

## Statistics
![Statistics_5k_Users](https://user-images.githubusercontent.com/88348124/156464922-d1bd30bc-059e-46ca-97a4-7eb9e6e84174.png)
As we could see, more than 50% of the User Session Log, and User History Log services failed. It is quite noticeable that the body of these two requests is small as compared with the body of other services. Moreover, there is no validation to store these two bodies in the database. The conclusion at the end.

# 5K Users
The system behaved comparatively well for 5k users than 1k users. Following are the measurements of the system from different parameters.
## Request Summary
![Request_Summary_5kk_Users](https://user-images.githubusercontent.com/88348124/156475551-701244dd-7dd2-4ac4-b412-9b0067acd3e9.png) <br>
As we have seen the summary for 1k users previously, it is surprising to see that fewer services had failed in 5k users than in 1k. In 1k, 16.93% of service requests failed, while in 5k, 14.82% of requests failed.

## Response Times
![Response_Times_5kk_Users](https://user-images.githubusercontent.com/88348124/156475577-5b161785-29ae-42d7-a568-c8ad466948b9.png)
Again, the same services, User Log, and User History had a delay to respond.

## Statistics
![Statistics_5kk_Users](https://user-images.githubusercontent.com/88348124/156475605-115b39e1-3dd9-407c-83e5-aa7b5dee0034.png)
The same services, User Log, and User History behaved differently for 5k users. In 1k users, more than 50% of these two services failed. While in 5k users, the failure rate reduced to less than 45% for both of these services.

## Throughput
![Throughput_5kk_Users](https://user-images.githubusercontent.com/88348124/156475634-7be8aff5-d6f7-4323-ac7e-02962bc1e670.png)
The throughput of the system reduced as time passed by.

# Conclusion
From comparing the system behavior for 5, 1k, and 5k users, we could conclude that: <br>
* The system was stable for 5 users. It was able to serve all the requests and respond in time.
* The system started failing from 10 users (the results can be seen in the branch), but we compared here the results of 1k and 5k users, as the responses were not as expected. We could expect that it would behave worst in 5k than in 1k users, but it did not. 
* For 1k and 5k users, the service which failed was common, User Log History and User Session History. In 1k users, the failure rate was more than 50% for these two services, while in 5k users, the failure rate was less than 45% for the same services.
* The request bodies of these two services are comparatively small than the remaining services moreover, there is no validation to persist these bodies in the database.
* It is to note that, the bodies of these two services will be always persisted in the database without any validation. While the other services require validation before persisting the entities.
* In this case, the bodies of User Log Service and User History Services are stored, The others are not stored as they are validated and if a similar entry exists, it is not stored.
* So we can say that persisting of the entities is time-consuming as it is creating a delay in the application, affecting the throughput.
* If we were to scale the application, probably vertical scaling would solve this issue, as we need more power and maybe another instance of database would make the throughput of the application high.

