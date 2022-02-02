Welcome to the terra wiki!

## Installation

Front end:


API gateway:

(Do the below steps in order).

1. Install docker. 
2. Create a docker network.  
  `docker network create terra_network`

3. Change the directory to
`cd api-gateway/`
4. Run `docker-compose up --build`


### Backend:



**Start the Rabbit MQ service**

1. Pull the rabbit MQ service from the docker hub and run the service.
  `docker run -d --network terra_network --hostname rabbitmqhost \
 --name rabbitmq -p 15672:15672 -p 5672:5672 rabbitmq:3-management`

**Start the data retrieval service**

2. Go to the service directory and start the service, Run the below commands to start the Django data-retrieval and plotting service.  
`cd data-retrieval-plotting-service/`   
`docker-compose up --build` 

Sample API end point:  
http://localhost:8000/fetch/data?start_date=**&station=**&end_date=** <br>
http://localhost:8000/fetch/data?start_date=2019-06-29T19:20&station=KCLE&end_date=2019-07-27T20:21. 

**Start the Weather forecasting service**

3. Go to the Weather forecasting service directory:  
`cd ..`  
`cd weather-forecasting-service/`  
`docker-compose up --build`  

Sample API end point:
http://localhost:8000/fetch/weather?start_date=**&station=** <br>
http://localhost:8000/fetch/weather?start_date=2019-06-30T10:20&station=KCLE




