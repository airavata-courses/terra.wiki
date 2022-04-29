### Prerequisite:
Make sure three volumes are attached to all the worker nodes. You can check the setup in this link: [Team-CloudElves-volume-setup](https://github.com/airavata-courses/CloudElves/wiki/Homework-4:-Custos-Attaching-Volumes-to-Worker-Nodes).  
```
df -h
```
You should see the below output in all the worker nodes.

<img width="500" alt="image" src="https://user-images.githubusercontent.com/58596028/165882064-a89a5805-4b10-42e4-a525-a1c01a702953.png">

### Setting up Postgres:
Ref: [Link](https://github.com/apache/airavata-custos/tree/develop/custos-utilities/deployment-scripts/keycloak)
1. Login to the master machine.
2. Install Helm. Ref:[Link](https://helm.sh/docs/intro/install/). You can run the below commands to install Helm.
```
curl https://baltocdn.com/helm/signing.asc | sudo apt-key add -
sudo apt-get install apt-transport-https --yes
echo "deb https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm
```
2. Copy the files from this [directory](https://github.com/apache/airavata-custos/tree/develop/custos-utilities/deployment-scripts/keycloak/postgresql) to your master machine. (You can clone the repo and cd to this directory)
3. Change the storage parameter in the pv.yaml, pv1.yaml, pv2.yaml files from "storage: 28Gi" to "storage: 10Gi".
4. Run the below commands to create Persistent volumes at the mount point. 
```
kubectl apply -f pv.yaml
kubectl apply -f pv1.yaml
kubectl apply -f pv2.yaml
```
5. In the [postgresql-values.yaml](https://github.com/apache/airavata-custos/blob/develop/custos-utilities/deployment-scripts/keycloak/postgresql/postgresql-values.yaml) file update the username and password (Line 138 and Line 143). It can be anything you want. 
```
kubectl create namespace keycloak
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install keycloak-db-postgresql bitnami/postgresql -f postgresql-values.yaml -n keycloak --version 10.12.3
```
6. Testing the database is up or not. 
```
To get the password for "postgres" run:

    export POSTGRES_ADMIN_PASSWORD=$(kubectl get secret --namespace keycloak keycloak-db-postgresql -o jsonpath="{.data.postgresql-postgres-password}" | base64 --decode)

To get the password for "<user name you provided>" run:

    export POSTGRES_PASSWORD=$(kubectl get secret --namespace keycloak keycloak-db-postgresql -o jsonpath="{.data.postgresql-password}" | base64 --decode)

To connect to your database run the following command, please replace your user name appropriately

    kubectl run keycloak-db-postgresql-client --rm --tty -i --restart='Never' --namespace keycloak --image docker.io/bitnami/postgresql:11.11.0-debian-10-r50 --env="PGPASSWORD=$POSTGRES_PASSWORD" --command -- psql --host keycloak-db-postgresql -U GIVEYOURUSERNAMEHERE -d postgresDB -p 5432

```

You should be able to login to the postgres shell when you run the last command. Also check the logs of the pods to make sure that there are no error messages. 

## Note:
* If you faced any issue while setting up postgres and want to start from step-3 (above). 
  * Make sure you delete the persistent volumes properly. 
  * Uninstall the postgres application via helm chart. 
  * Delete the 'keycloak' namespace. 
