Prerequisites: Setting up the SDK. [Link](https://github.com/airavata-courses/terra/wiki/Setting-up-Custos)  
Host: js-169-225.jetstream-cloud.org


### Test strategy:
Goal: We are load testing to see where our custos setup is breaking. 

Scenario -1 :
We have tested up to 16 end points with 50 concurrent users and 1 seconds ramp up time. 


<img width="400" alt="image" src="https://user-images.githubusercontent.com/58596028/167054047-a5207aeb-3f29-4d24-8dd7-c4ffdb4fb7ea.png">

Detailed Results:  
<img width="800" alt="image" src="https://user-images.githubusercontent.com/58596028/167054209-ad5a9908-ce3f-4632-bdb5-c5800008f577.png">  
Response time:  
<img width="800" alt="image" src="https://user-images.githubusercontent.com/58596028/167054283-0335447b-c5bd-4841-a863-bc92f17bbcda.png">  
Transactions per seconds:    
<img width="800" alt="image" src="https://user-images.githubusercontent.com/58596028/167054462-e02ddf71-40cd-4de1-a9f0-dc2067e8aba8.png">  
Labels:   
<img width="800" alt="image" src="https://user-images.githubusercontent.com/58596028/167054483-0709522c-9d3d-4e1e-bcbe-abf18e7d2eb2.png">  

Observations:
* Mostly the user services are seen with a higher failure rate. The one pod that is always crashing was iam-admin-core-service. Most other pods were stable during the test. 
* This pod can be a single point of failure for several user activity end points. 
What could we do to improve it?
* Increase the memory limits, increase number of pods. (Basically autoscaling based on load).

Note: We were using a simple vanilla custos setup on a Kubernetes cluster with only 2 worker nodes, our results can be misleading. 

Things we could have done:
* We don't have much idea about the functionality of the custos, most of the time has been spent in deploying the custos. 
* Adding more worker nodes. Currently, we only have 2 worker nodes. 
* Enable autoscaling at pod level. We just used the vanilla version of the custos deployment with a minimum number of pods to make a working cluster. 



