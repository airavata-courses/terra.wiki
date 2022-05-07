### What is Custos?

* Custos, a software framework that provides common security operations for science gateways, including user identity and access management, gateway tenant profile management,  secrets management, and groups and sharing management. It is a scalable microservice architecture that can provide highly available, fault tolerant operations.
* To be precise, It connects the scientific community/researchers safely to a cyberinfrastructure center for accessing powerful compute resources.  **A security as a service.**  
<img width="500" alt="image" src="https://user-images.githubusercontent.com/58596028/167072034-55e3e715-c321-4363-a487-f24e0c3daad4.png">

* Custos features are grouped into three components: user management (including support for authentication), groups management  for controlling access to the digital objects created and managed by a gateway, and secrets management for managing secret information (such as OAuth2.0 access tokens, private keys, and passwords) needed to access remote resources. 

#### Through out the setup we had installed several things from keycloak, so what is Keycloak?

* Keycloak is used for Identity management. We don't have to deal with login forms, authenticating users, and storing users information. Keycloak does the heavy lifting. 

<img width="970" alt="image" src="https://user-images.githubusercontent.com/58596028/167069497-9d86beec-f6ad-4562-af8a-f97cf1d4e97e.png">

Once the user is authenticated, say via Google. The user is given a token which can be used to talk with the micro-services/rest API's securely. 

#### Hashicorp and Vault
In custos Hashicorp vault is used for secret management. It safely manages secrets & protects sensitive data. 


### How tenant is registered?
<img width="714" alt="image" src="https://user-images.githubusercontent.com/58596028/167070390-c3bc7fdd-7ffb-47a5-ab70-f7ea84bcebb5.png">

A good testing strategy:
As you can see above for creating a Tenant several micro-services are involved in communication. One way to test such scenarios would be to identify which operation is having higher latency through out this pipeline. For e.g: For tenant creating if it takes 10sec, and 7 sec in that takes for creating a Realm in keycloak. Keycloak is the bottleneck. (Given the time we had left after deployment, we were not able to test these kinds of scenarios).   



Prerequisites: Setting up the SDK. [Link](https://github.com/airavata-courses/terra/wiki/Setting-up-Custos)  
Host: js-169-225.jetstream-cloud.org


### Test strategy:
Goal: We are load testing to see where our custos setup is breaking. We want to try different number of users with different ramp-up times and see how the application we set up is behaving.

Scenario -1 :
We have tested up to 16 endpoints with 50 concurrent users and 1 seconds ramp up time. 


<img width="400" alt="image" src="https://user-images.githubusercontent.com/58596028/167054047-a5207aeb-3f29-4d24-8dd7-c4ffdb4fb7ea.png">

Detailed Results:  
<img width="800" alt="image" src="https://user-images.githubusercontent.com/58596028/167054209-ad5a9908-ce3f-4632-bdb5-c5800008f577.png">  
Response time:  
<img width="800" alt="image" src="https://user-images.githubusercontent.com/58596028/167054283-0335447b-c5bd-4841-a863-bc92f17bbcda.png">  
Transactions per seconds:    
<img width="800" alt="image" src="https://user-images.githubusercontent.com/58596028/167054462-e02ddf71-40cd-4de1-a9f0-dc2067e8aba8.png">  
Labels:   
<img width="800" alt="image" src="https://user-images.githubusercontent.com/58596028/167054483-0709522c-9d3d-4e1e-bcbe-abf18e7d2eb2.png">  

### Scenario - 2:
Endurance Testing: It is one type of performance testing where the testing is conducted to evaluate the behavior of the system when a significant workload is given continuously <br>
We tested our application with multiple sets of user settings. The application was well until 1000 samples for each request (Ignoring a few minimal failures) so we pushed it harder to 100 users, with 50 loops for 17 services, totaling 85000 samples/requests. The results were not as expected as compared with the failures with 1000 samples one. So we are sharing those results, considering the worst-case scenario.

#### We tried a setting of 100 users with 50 loops. 
For user management APIs, the loop around time was 120 seconds, just to test a different setting.
![RS_2](https://user-images.githubusercontent.com/88348124/167206549-e2e86db4-7381-4000-a199-00234c3cc2c3.png) <br>
The system was stable at the beginning, but slowly the performance deteriorated. 
#### Statistics:
![Stats](https://user-images.githubusercontent.com/88348124/167207096-eb934ca0-1aeb-44d0-9022-5e749bfef647.png)
As we can see above, most of the requests failed for user-management APIs. The "update user profile", "Get users", "reset password", and "get user status", were all part of user-management APIs. The same services had a higher failure rate for the already deployed custos.
#### Response Times:
![Response_Times](https://user-images.githubusercontent.com/88348124/167212270-979aef18-fe1a-4cef-8207-205f07af2606.png) <br>
The response time increased with an increase in requests. Nearly for all services, the response time was higher. The create group service had the highest response time in the end.



Observations:
* Mostly the user services are seen with a higher failure rate. The one pod that is always crashing was iam-admin-core-service. Most other pods were stable during the test. 
* This pod can be a single point of failure for several user activity endpoints. 
What could we do to improve it?
* Increase the memory limits, increase the number of pods. (Basically autoscaling based on load).
* Every operation might have involved talking with keycloak pod for authentication/token verification. Instead of directly talking to keycloak if there is a way for the microservice to validate the token credential in the service itself. It would have reduced the impact on the IAM service. 
* Although we were not sure we were wondering if vault is really necessary when we have keycloak. If keycloak can also act as a secret management service we could have combined the services. 



Note: We were using a simple vanilla custos setup on a Kubernetes cluster with only 2 worker nodes, our results can be misleading. 

Things we could have done:
* We don't have much idea about the functionality of the custos, most of the time has been spent in deploying the custos. 
* Adding more worker nodes. Currently, we only have 2 worker nodes. 
* Enable autoscaling at pod level. We just used the vanilla version of the custos deployment with a minimum number of pods to make a working cluster. 






