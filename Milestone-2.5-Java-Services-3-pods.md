We tested Java services in 3 pods for a different set of users. The results were quite significant than 1 pod.
# 5K users, 10 seconds <be>
We tested specifically 2 services, User Registration-Local and User-Registration-SSO. Because these two services were frequently failing in 1 pod setting.
## Request Summary
![Request_Summary_3_Pods_5k_Users](https://user-images.githubusercontent.com/88348124/157135070-5f53b4d7-32b9-4f3c-a229-7670d0944bc2.png) <br>
Out of the total request made, 14.31% failed.
## Response Time
![Response_Times_3_pods_5K_Users](https://user-images.githubusercontent.com/88348124/157135188-5c4ba36b-4bc6-4b49-96b7-cf7443ee6453.png)
The user-registration-SSO service performed bad since the beginning. While the User Registration service performed bad after the 90<sup>th</sup> percentile.
## Errors
![Errors_3_Pods_5k_users](https://user-images.githubusercontent.com/88348124/157135525-14459ea8-77bc-41c4-8cab-297212472fa7.png)
As we could see, the services were waiting for connection but ultimately it was timed out due to long waits. The second most frequent was broken pipe. Which happened due to the busy socket. As it consumes socket # 3306 for communicating with the MySQL DB.

