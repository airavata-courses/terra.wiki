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
![Summary_5k_Users](https://user-images.githubusercontent.com/88348124/156464755-929f1911-9671-4a7a-9e42-0e759b7b942b.png)


## Response Time
![Response_Times_5k_Users](https://user-images.githubusercontent.com/88348124/156464888-b98d31e9-f6db-4ff0-8c9a-b9b6a739ad33.png)
## Statistics
![Statistics_5k_Users](https://user-images.githubusercontent.com/88348124/156464922-d1bd30bc-059e-46ca-97a4-7eb9e6e84174.png)

# 5K Users
## Request Summary
![Request_Summary_5kk_Users](https://user-images.githubusercontent.com/88348124/156475551-701244dd-7dd2-4ac4-b412-9b0067acd3e9.png)
## Response Times
![Response_Times_5kk_Users](https://user-images.githubusercontent.com/88348124/156475577-5b161785-29ae-42d7-a568-c8ad466948b9.png)
## Statistics
![Statistics_5kk_Users](https://user-images.githubusercontent.com/88348124/156475605-115b39e1-3dd9-407c-83e5-aa7b5dee0034.png)
## Throughput
![Throughput_5kk_Users](https://user-images.githubusercontent.com/88348124/156475634-7be8aff5-d6f7-4323-ac7e-02962bc1e670.png)


