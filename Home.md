Welcome to the SpringCloudBasicFlow wiki!

This is the basic flow of Spring cloud projects.

This project does the following-
1) Starts Eureka for Service registry at localhost: 8761
2) Starts Zuul for Gateway service as well as load balancing at localhost:9000
3) A rest application with embedded H2 database, initialization SQL script for dummy data, need to start multiple instances, first it will register itself with Eureka, then will be available through Zuul.
4) Config server is also present to check the flow of dynamic updates.

# Zuul routes-
### localhost:9000/routes    
        shows all the available routes

### localhost:9000/library/books  
        shows the contents from on of the rest app. here 'library' is the registered service name with eureka.
