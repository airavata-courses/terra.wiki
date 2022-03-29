Plan of action:
* From the Ansible host machine, we will create several new instances using ansible playbook and setup Kubernetes cluster on top of these instances. 
* Kubernetes setup will have 1 master and several worker nodes. 

Steps:
We need an instance to set up Ansible first. This can be a local or a remote machine. We chose Ansible here.
1. Create SSH-key.  
```
sudo su
ssh-keygen
```
This will generate public and private keys. we will use this key later to SSH connect to the instances we create.

2. Copy the openrc.sh file to this instance. You can follow the steps in this [Link](https://docs.jetstream-cloud.org/ui/cli/openrc/) to download the openrc file.  And then Run the following command,
``` 
source <openrc.sh>
```  
This will just save the environment variables to our localhost which we need to connect to the OpenStack python client. 
   
3. Make sure you have a public IP available. This can be created in the exosphere environment or running the following command. Ignore this step if you have a IP address available.
```
pip3 install python-openstackclient
openstack floating ip create public
```
3. Paste the IP address you created in the first line below and run the following code. 
We need to modify the availability zones and external network in cluster.tfvars file. We have modified it based on our configuration for the project. Please modify it accordingly. 
```
  export IP=149.165.152.125
  git clone https://github.com/GowthamChowta/jetstream_kubespray.git &&
  cd jetstream_kubespray &&
  git checkout -b branch_v2.15.0 origin/branch_v2.15.0 &&
  cd .. &&
  git clone https://github.com/airavata-courses/terra.git &&
  cd terra &&
  git checkout ansible-kub-setup &&
  bash instance_creation.sh
```
4. Kubernetes is installed successfully and all the control node can talk to all the worker nodes now. To test the setup, you can ssh to the master machine and check the nodes connected. 
```
ssh ubuntu@$IP
sudu su
kubectl get nodes
```

Additional Information:
For knowing what is the external network you are currently in:
```
OpenStack network list --external 
```
For knowing the availability zone available for you. 
```
Openstack availability zone list
```


