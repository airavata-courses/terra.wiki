###
As we are having issues with networks when creating a Kubernetes cluster using Rancher. I am directly creating a Bare-metal Kubernetes cluster with 1 master and 2 workers. The below script only creates 2 workers. You need to modify the instance-creation.sh script if you want more workers. 

### Plan of action:
* Using terraform and OpenStack CLI we will create the instances. (master and worker nodes).
* Using Ansible playbooks we will connect to the above instances and run the playbooks to setup kubernetes.
* Finally connect to the master node and run Kubernetes yaml files for starting deployments and services. 

### Steps:
We need an instance to set up Ansible first. This can be a local or a remote machine. We chose a remote machine with Ubuntu image. Login to the machine and open the terminal
1. Create SSH-key. 
```
sudo su
ssh-keygen
```
This will generate public and private keys. we will use this key later to SSH connect to the instances we create.

2. Copy the openrc.sh file to this instance. You can follow the steps in this [Link](https://docs.jetstream-cloud.org/ui/cli/openrc/) to download the openrc file. Remember to just enter the Name and expiration date only. (No need to setup other fields) And then Run the following command, 
``` 
source <openrc.sh>
```  
This will just save the environment variables to our localhost which we need to connect to the OpenStack python client. 
To test whether you copied the right openrc.sh file.
```
pip3 install python-openstackclient
openstack flavor list
```
You should see the below output:  
<img width="587" alt="image" src="https://user-images.githubusercontent.com/58596028/165875498-afeda0f1-8f97-4a16-8e0d-768cd93ef946.png">

   
3. Make sure you have a public IP available. This can be created in the exosphere environment or running the following command. Ignore this step if you have an public IP address available. 
```

openstack floating ip create public
```
Note: This will be the IP address of the master machine. 

3. Copy the contents [instance-creation.sh](https://github.com/airavata-courses/terra/blob/ansible-kub-setup/instance-creation.sh) into your VM (You can create an empty instance-creation.sh file and paste the contents  ). Paste the IP address you created in the first line below and run the following code. 
The below code will setup 1 master and 2 worker Kubernetes cluster. It should take 10-12 mins to setup the cluster.

```
  export IP=<IP-Address>
  export CLUSTER=<Any-name>
  bash instance-creation.sh
```

Here is an example format:
```
  export IP=149.222.111.223
  export CLUSTER=terraclu
  bash instance-creation.sh
```


4. If you are not logged-in in master automatically, follow the below step or skip.
```
ssh ubuntu@$IP
(or)
ssh ubuntu@<IPADDRESS>
# Go to root user
sudo su
```
5. Test the cluster. (make sure you do ``` sudo su ``` before it)
```
kubectl get pods -A
```
You should see some pods and they are in running state. 

## Note:

**How to access the master node/worker nodes?**

You can access the master node/worker nodes only from the machine you ran the above ansible scripts. After you ran the above script you can update the authorized keys to login from your local machine itself. 

**Not able to see the pods in Master machine?**

Make sure you login as root user using the command. ```sudo su``` and then check for pods.

**The above script will not attach any volumes. We need to do it manually**  
Here is a nice [write up](https://github.com/airavata-courses/CloudElves/wiki/Homework-4:-Custos-Attaching-Volumes-to-Worker-Nodes) from Team CloudElves. Please follow that to attach volumes before proceeding to the next step. 
