Welcome to the terra wiki!

## Installation

Front end:

API gateway:

### Backend:

(Do the below steps in order).

1. Install docker. 
2. Create a docker network.  
  `docker network create myapp_net`

**Start the Rabbit MQ service**

3. Pull the rabbit MQ service from the docker hub and run the service.
  `docker run -d --network myapp_net --hostname rabbitmqhost \
 --name rabbitmq -p 15672:15672 -p 5672:5672 rabbitmq:3-management`

**Start the data retrieval service**

4. Go to the service directory and start the service, Run the below commands to start the Django data-retrieval and plotting service.  
`cd data-retrieval-plotting-service/`   
`docker-compose up` 

**Start the Weather forecasting service**

5. Go to the Weather forecasting service directory:  
`cd ..`  
`cd weather-forecasting-service/`  
`docker-compose up`  




