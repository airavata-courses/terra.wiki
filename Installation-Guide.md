Welcome to the terra wiki!

Pre-requisite Software packages:
1. Docker (Ref: [Docker setup](https://docs.docker.com/get-docker/))
2. Node (Ref:[Node setup](https://nodejs.dev/learn/how-to-install-nodejs))

## Installation

### Front end:🖥️
1. Go to the front end directory.   
`cd terra_project1_frontend/`  
2. Install node project.   
`npm install `
3. Start the front end application
`npm start`

### API gateway:

(Do the below steps in order).

1. Open the docker desktop app and make sure the docker daemon is up and running.  
2. Create a docker network.  
  `docker network create terra_network`

3. Change the directory to
`cd api-gateway/`
4. Run `docker-compose up --build`


### Backend:⚙️

#### Starting Database services and message queue services

**Start the Rabbit MQ service**

1. Pull the rabbit MQ service from the docker hub and run the service.
  `docker run -d --network terra_network --hostname rabbitmqhost 
 --name rabbitmq -p 15672:15672 -p 5672:5672 rabbitmq:3-management`

**Start the MYSQL service**

1. Go to team.terra
`cd user.session.management/DB_docker`  
2. Build the SQL container. 
`docker build . -t sql-standalone`  
3. Run the SQL container on the same network    
`docker run --name mysql-standalone --network terra_network -e MYSQL_ROOT_PASSWORD=Team_terra125 -d sql-standalone`  


**Start the data retrieval service**

1. Go to the service directory and start the service, Run the below commands to start the Django data-retrieval and plotting service.  
`cd data-retrieval-plotting-service/`   
`docker-compose up --build` 

Sample API end point:  
http://localhost:8000/fetch/data?start_date=**&station=**&end_date=** <br>
http://localhost:8000/fetch/data?start_date=2019-06-29T19:20&station=KCLE&end_date=2019-07-27T20:21. 

**Start the Weather forecasting service**

1. Go to the Weather forecasting service directory:  
`cd ..`  
`cd weather-forecasting-service/`  
`docker-compose up --build`  

Sample API end point:
http://localhost:8000/fetch/weather?start_date=**&station=** <br>
http://localhost:8000/fetch/weather?start_date=2019-06-30T10:20&station=KCLE

**Start Java Services**

 
(Please wait till the SQL 3306 port is open, usually, it takes 1-2 mins).  
1. Build the Java session services docker container  
`cd user.session.management/`  
`docker build . -t team-terra`    
2. Run the Springboot Java session management service container.  
`docker run -p 8888:8888 --name service-sql --network terra_network -d team-terra`



