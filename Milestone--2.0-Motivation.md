Goal: To find the limits of the application built in Milestone-1. All the microservices need to be dockerized and have to be auto-scaled, replicated based on the load.


Checklist:
- [X] Kubernetes setup for all the microservices.
- [X] Load testing of all the microservices and clearly articulate the results.
- [X] Fix minor issues in Milestone-1. 

Load testing is performed using Jmeter. For each service, we tested the maximum throughput that is possible with 1, 3 and 5 replicas with different ramp-up times. 

