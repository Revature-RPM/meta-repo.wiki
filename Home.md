# Revature Project Manager
This is the Java application that serves as the MSA server-side.

# Objective

Serves as a REST-ful server-tier connection to the client-tier and the persistence tier. Receives user input from the client-tier, processes endpoint, then selects applicable service to deal with input. Service then performs its specific function and communicates with persistence-tier. Depending on service’s function, information in the persistence tier is either modified or retrieved and then propagated back to the client-tier.

# Services

[Eureka-service](https://github.com/1810-oct08-java-usf/eureka-service/wiki/Eureka-service) - Eureka (service registry) for the MSE supporting RPM

[Zuul-service](https://github.com/1810-oct08-java-usf/zuul-service/wiki/Zuul-service) - Zuul (gateway service) for the MSE supporting RPM

[Auth-service](https://github.com/1810-oct08-java-usf/auth-service/wiki/Auth-service) - Authentication microservice for the MSE supporting RPM

[Project-service](https://github.com/1810-oct08-java-usf/project-service/wiki/Project-service) - Project microservice for the MSE supporting RPM

# Central Configuration Repository

[Configuration-repo](https://github.com/1810-oct08-java-usf/configuration-repo/wiki) - holds all microservice configuration files.