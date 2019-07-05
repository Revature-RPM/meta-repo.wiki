# Deploying Locally
### Services
Open git bash and clone the meta-repo into a new folder
1. `git clone https://github.com/Revature-RPM/meta-repo`
2. `cd meta-repo`

Open up the IDE and import all the microservices (using Eclipse/STS go to file -> Open Projects from File System and upload all projects in the meta-repo)

1. Start the config-service
2. Start eureka-service
3. Start zuul-service
4. Start the rest of the services 

### Client
1. `npm install`
2. `ng serve -o`