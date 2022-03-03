We have enabled Auto scaling of all the containers based on the CPU and memory utilization. 

As an example, for the data retrieval service we are starting with 2 pods and for the weather forecast service we are starting with 1 pods and slowly increasing the load.


As seen below, it takes some time for the Kubernetes autoscaler to see find the pods and estimate the resources. 

<img width="787" alt="image" src="https://user-images.githubusercontent.com/58596028/156474603-ad6028ca-99fd-4573-911f-c4548d4561f7.png">

As the utilization crossed more than 10% for the service a new pods is instantiated.  

<img width="804" alt="image" src="https://user-images.githubusercontent.com/58596028/156476871-c1891e90-f097-46e1-bffe-9ef848a2b326.png">

After 40 mins both the pods are increased to the max pods i.e. 10. 


