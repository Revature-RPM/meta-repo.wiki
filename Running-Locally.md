The purpose of this page is to provide guidance on running this MSE locally. Each microservice contains a yml file (i.e. auth-service.yml, project-service.yml, etc) under src/main/resources folder. There will be an [microservice name]-application.yml file to be used to run locally. It is most notable that you must open each yml file and comment out the configurations of each in order for the application.yml file to work properly under src/main/resources folder. 

The location of the [microservice name]-application.yml files is found at the [configuration-repo](https://github.com/Revature-RPM/configuration-repo). Each file contains a comment stating that it is used for running locally.

You will also need to configure the [Environment Variables](https://github.com/Revature-RPM/meta-repo/wiki/Getting-Started).
