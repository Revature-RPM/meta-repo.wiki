# Revature Project Management System
The Revature Project Management (RPM) system is a web application that can be used to record metadata information regarding completed full-stack projects. Authenticated users can submit project information, which is then approved by an administrator. Using repository links provided during project submission, project codebases will be pulled and made available for viewing. This application will provide administrators the ability to deploy the application onto dynamically allocated cloud resources so that it can be evaluated in the state it was in during its original presentation.

# Purpose of this repository
This is repository is a meta-repository that can be used to pull all of the individual microservices used to support the [Angular UI](https://github.com/Revature-RPM/ng-ui/wiki) for the RPM system.

# Objective
This microservice ecosystem (MSE) serves as a RESTful server-tier connection to the client-tier and the persistence tier. This MSE is following a configuration-first pattern, which means that _all_ services retrieve their configuration from a deployed configuration service. For information on how to deploy this MSE locally, without relying on the deployed configuration service, please see [Deploying Locally](https://github.com/Revature-RPM/meta-repo/wiki/Deploying-Locally).

Regarding the data flow of this MSE, all requests are received by the gateway service, which leverages a service registry fetched from a discovery service. Using routes, found within a configuration file, to forward requests to the appropriate business service. The business service interacts with its own persistence tier (embedded DBs as of December 2018) and resolves the request, providing a response which is routed back to the original sender through the gateway service.

The current (December 2018) security configurations of this MSE leverages the Spring Security framework. The gateway service has the configuration to only permit authenticated users (those possessing a valid JWT token within an Authorization header) to the `project-service`. All requests are permitted to go to the `auth-service`, which has its own security configuration to protect sensitive endpoints, while still allowing access to login and registration endpoints. Please see the security configuration notes on the respective repositories for more information.

# Services

[Eureka-service](https://github.com/Revature-RPM/eureka-service/wiki/Eureka-service) - Eureka (discovery service) for the MSE supporting RPM

[Zuul-service](https://github.com/Revature-RPM/zuul-service/wiki/Zuul-service) - Zuul (gateway service) for the MSE supporting RPM

[Auth-service](https://github.com/Revature-RPM/auth-service/wiki/Auth-service) - Authentication microservice for the MSE supporting RPM

[Project-service](https://github.com/Revature-RPM/project-service/wiki/Project-service) - Project microservice for the MSE supporting RPM

# Central Configuration Repository

[Configuration-repo](https://github.com/Revature-RPM/configuration-repo/wiki) - holds all microservice configuration files.