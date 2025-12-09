# Youtube Demo Link
https://youtu.be/Ogmf1M3W-YM

# Links to Github Repositories Containing Each of the 5 Services
- store front: https://github.com/Matthew-Parsons/store-front-L8
- store admin: https://github.com/Matthew-Parsons/store-admin-L8
- product service: https://github.com/Matthew-Parsons/product-service-L8
- order service: https://github.com/Matthew-Parsons/order-service-L8
- makeline service: https://github.com/Matthew-Parsons/makeline-service-L8

# Docker Hub Image Links
- store front: https://hub.docker.com/repository/docker/matthewclouddev/store-front-final/general
- store admin: https://hub.docker.com/repository/docker/matthewclouddev/store-admin-final/general
- product service: https://hub.docker.com/repository/docker/matthewclouddev/product-service-final/general
- order service: https://hub.docker.com/repository/docker/matthewclouddev/order-service-final/general
- makeline service: https://hub.docker.com/repository/docker/matthewclouddev/makeline-service-final/general

# Architecture Diagram
![alt text](Final-Project-Architecture-Diagram.png)

# Application Explanation
- the store front displays to customers the products available for purchased based on data from the product service
- the store admin shows records of all orders that have not been processed yet
- the product service tells the store front and store admin what products are available
- the order service accepts orders from the store front and sends them to the rabbitMQ to await processing
- the makeline service sends orders from the rabbitMQ to the mongoDB to be archived

# Deployment Instructions
1. run the all-in-one yaml file in the deployment files folder (also in store-front-l8)
2. trigger a publish on each of the repos to initiate the CI/CD
3. run kubectl get services to get the store-front and store-admin external IPs
4. go to http://<external ip> to access the store front and store admin respectively

# .yaml Files
All .yaml files are in the /deployment-files folder
