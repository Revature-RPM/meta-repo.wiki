The purpose of this page is to provide guidance on running RPM locally. Each microservice contains a bootstrap.yml file under /resources folder. There will be an application.yml file to be used to run locally. It is most notable that you must open each bootstrap.yml file and comment out the configurations of the bootstrap.yml in order for the application.yml file to work properly. 

Please ensure that the application.yml file has the correct port numbers for each microservice as such:

Zuul: 8762<br>
Eureka: 8761
Configuration: 8888
Auth-service: 100001
Project-service: 100002

The location of the application.yml files are found at the [configuration-repo wiki](https://github.com/Revature-RPM/configuration-repo).