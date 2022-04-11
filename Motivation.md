## Goal:
* Launch instances and setup Kubernetes with a single script and run the application on it. Build a CI-CD pipeline for all the services. 


## Checklist:
- [X] Setup OpenStack API for launching instances using Terraform. 
- [X] Use Ansible to install Kubernetes on the instances launched. 
- [X] Build CI-CD pipeline for all the micro services. With just a github commit an entire CI-CD pipeline should be triggered. 
- [X] Incorporate plotting the Meera -2 dataset. 
- [X] Solve Thudering Herd Problem.
- [X] Incorporate message queue style communication where ever possible.
- [X] Configure Secrets. 

## Updated Architechture:

![Group 37 (2)](https://user-images.githubusercontent.com/58596028/162120561-2311df73-9b86-48c8-99b6-f544a2bf4e56.png)


* Message queues are used where ever necessary for inter service communication. 
* Redis Cache is used for caching the output and for solving the Thundering herd problem using the locking mechanism it provides.

## Configuring Secrets:
We used Kubernetes config Map to pass the environment variables needed to run the application. Ideally we do not want to push this to public Github. (But for demonstration purpose we did not remove this). You can find all the config maps in this [folder](https://github.com/airavata-courses/terra/tree/ansible-kub-setup/Kubernetes%20files). 


## Setup:
We have 2 nodes one will act as master node and one will act as worker node. The master node IP is 149.165.153.12 and the worker node IP is 149.165.152.135.   Our application is running on master node.  
<img width="694" alt="image" src="https://user-images.githubusercontent.com/58596028/162123044-8b3cb7a6-7a09-49f4-b25d-eacc5d52d23f.png">

Here are the services running on those pods:  
<img width="877" alt="image" src="https://user-images.githubusercontent.com/58596028/162122842-d7d76c6d-4730-41f4-891e-30c155a48a60.png">


## Tasks
* [Launching instances and setting up Kubernetes](https://github.com/airavata-courses/terra/wiki/Launching-instances-on-Jetstream-using-Ansible-and-setting-up-Kubernetes)
* [CI-CD pipeline](https://github.com/airavata-courses/terra/wiki/CI-CD-pipeline.)
* [Solving Thundering Herd Problem](https://github.com/airavata-courses/terra/wiki/Solving-Thundering-Herd-Problem.)

## Visualization:
Our website is live on:
http://dca0-149-165-153-12.ngrok.io/

