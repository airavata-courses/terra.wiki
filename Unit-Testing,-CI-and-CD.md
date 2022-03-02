### Unit testing the API gateway:

After all the services are up and running. 

Go to the shell of the api-gateway container through the docker app or run.  
`cd api-gatway`  
`docker-compose backend \bin\sh`   
Run the following command to run the tests.  
`pytest`  

### CI setup with Github Actions. 
Basic unit tests are automatically run when ever a push or pull request is made into the develop branch. 
![](https://i.imgur.com/iFxRAbt.png)
Screenshot For running unit tests when a push or pull is updated on the api-gateway branch. 

### Unit test result for Java services and code coverages:
![](https://user-images.githubusercontent.com/88348124/156404485-fdadcc41-66a9-47c3-9729-07eaf26de3b6.png)



