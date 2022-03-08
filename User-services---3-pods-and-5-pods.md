With 3 pods:  
<img width="1208" alt="image" src="https://user-images.githubusercontent.com/58596028/156826523-1313563d-ea97-4fa8-94df-408b8cadfe18.png">

With 5 pods:  
<img width="1196" alt="image" src="https://user-images.githubusercontent.com/58596028/156831138-8e954119-ed60-4670-a4c2-4cb9bf23563a.png">

Terminal Output:  
<img width="587" alt="image" src="https://user-images.githubusercontent.com/58596028/156831195-262c4e76-343f-4342-ae4a-dcde3cd4fb8b.png">

# User Service pods Analysis

We tested Java services in 3 pods for a different set of users. The results were quite significant than 1 pod.
## 5K users, 10 seconds <br>
We tested specifically 2 services, User Registration-Local and User-Registration-SSO. Because these two services were frequently failing in 1 pod setting.
### Request Summary
![Request_Summary_3_Pods_5k_Users](https://user-images.githubusercontent.com/88348124/157135070-5f53b4d7-32b9-4f3c-a229-7670d0944bc2.png) <br>
Out of the total request made, 14.31% failed.
### Response Time
![Response_Times_3_pods_5K_Users](https://user-images.githubusercontent.com/88348124/157135188-5c4ba36b-4bc6-4b49-96b7-cf7443ee6453.png)
The user-registration-SSO service performed badly since the beginning. While the User Registration service performed bad after the 90<sup>th</sup> percentile.
### Errors
![Errors_3_Pods_5k_users](https://user-images.githubusercontent.com/88348124/157135525-14459ea8-77bc-41c4-8cab-297212472fa7.png)
As we could see, the services were waiting for connection but ultimately it was timed out due to long waits. The second most frequent was broken pipe. Which happened due to the busy socket. As it consumes socket # 3306 for communicating with the MySQL DB.

## 6K users, 100 seconds <br>
We reduced the overhead on the system by testing 6000 users for 100 seconds. The results were better than 5000 users as seen above.
### Request Summary
![Request_Summary_3_Pods_6k_Users](https://user-images.githubusercontent.com/88348124/157138143-8bbd9cae-a32b-402a-8ce2-0972a5dce472.png) <br>
Compared with 5k users as seen above, fewer services failed this time.
### Response Time
![Response_Times_3_pods_6K_Users](https://user-images.githubusercontent.com/88348124/157138277-25a5f9b4-4054-4f05-96d2-38700e03a751.png)
The system was able to serve all the requests evenly. except for fewer services, the response time was high.
### Errors
![Errors_3_Pods_6k_users](https://user-images.githubusercontent.com/88348124/157138383-5e9cd3b6-939b-445a-b652-168bb5fc4c43.png)
Compared with the error in the 5k setting, 6k users had fewer errors. Most of them were 500, internal Server Error. This type of error was unseen in the 5k user setting.

## 5K users, 100 seconds
We tested the remaining services, which were not discussed above; User History [Get] and User History Log, for 5k users, 100 seconds. 
### Request Summary
![Request_Summary_3_Pods_5k_Users_history](https://user-images.githubusercontent.com/88348124/157140092-50b4af71-93f1-4670-95e7-3b54c2ebad8b.png) <br>
The User History [Get] gets the search history of the user. While the User History Log posts the user search history.
### Response Time
![Response_Times_3_pods_5K_Users_history](https://user-images.githubusercontent.com/88348124/157140660-9bbe39f7-310d-425e-9be3-05fd58674e42.png)
### Errors
![Errors_3_Pods_5k_users_history](https://user-images.githubusercontent.com/88348124/157144780-a8eb6d2e-6f0e-4f2e-9170-871fd2061f42.png)
Most of the errors were Connection exceptions. Maybe the services were starving for too long and eventually, the request was timed out. 

## Conclusion
If we were to scale the system, we could add more services and 1-2 more database instances. If we see the errors in this setting, most were due to request starvation, and then the request was timed out.

