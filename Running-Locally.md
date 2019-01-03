The purpose of this page is to provide guidance on running RPM locally. Each microservice contains a yml file (i.e. auth-service.yml, project-service.yml, etc) under src/main/resources folder. There will be an application.yml file to be used to run locally. It is most notable that you must open each yml file and comment out the configurations of each in order for the application.yml file to work properly under src/main/resources folder. 

Please ensure that the application.yml file has the correct port numbers for each microservice as such:

Zuul: 8762<br>
Eureka: 8761<br>
Configuration: 8888<br>
Auth-service: 100001<br>
Project-service: 100002<br>

The location of the application.yml files is found at the [configuration-repo](https://github.com/Revature-RPM/configuration-repo).

You will also need to configure the [Environment Variables](https://github.com/Revature-RPM/meta-repo/wiki/Getting-Started).
