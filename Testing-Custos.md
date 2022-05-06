For the Custos which we built and deployed on our own, we performed Endurance Testing. <br>
Endurance Testing: It is one type of performance testing where the testing is conducted to evaluate the behavior of the system when a significant workload is given continuously <br>
We tested our application with multiple sets of user settings. The application was well until 1000 samples for each request (Ignoring a few minimal failures) so we pushed it harder to 100 users, with 50 loops for 17 services, totaling 85000 samples/requests. The results were not as expected as compared with the failures with 1000 samples one. So we are sharing those results, considering the worst-case scenario.
## Overall Summary:
We tried a setting of 100 users with 50 loops. For user management APIs, the loop around time was 120 seconds, just to test a different setting.
![RS_2](https://user-images.githubusercontent.com/88348124/167206549-e2e86db4-7381-4000-a199-00234c3cc2c3.png) <br>
The system was stable at the beginning, but slowly the performance deteriorated. 
## Statistics:
![Stats](https://user-images.githubusercontent.com/88348124/167207096-eb934ca0-1aeb-44d0-9022-5e749bfef647.png)
As we can see above, most of the requests failed for user-management APIs. The update user profile, Get users, reset password, and get user status, were all part of user-management APIs. The same services had a higher failure rate for the already deployed custos.
## Response Times:
![Response_Times](https://user-images.githubusercontent.com/88348124/167212270-979aef18-fe1a-4cef-8207-205f07af2606.png) <br>
The response time increased with an increase in requests. Nearly for all services, the response time was higher. The create group service had the highest response time in the end.

