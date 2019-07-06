### Meta
1. `npm i -g meta`

This downloads `meta` NPM package and allows you to execute `meta` commands.
(only do this if you don't have meta installed on your system)

For more information on `meta`, [CLICK HERE](https://www.npmjs.com/package/meta)

### Services
Open git bash and clone the meta-repo into a new folder
1. `git clone https://github.com/Revature-RPM/meta-repo`

Move into the meta-repo

2. `cd meta-repo`

Clone all the dev branches of each of the repositories and the master of the configuration repo.

3. `meta git update`



Open up the IDE and import all the microservices (using Eclipse/STS go to file -> Open Projects from File System and upload all projects in the meta-repo)

1. Start the config-service
2. Start eureka-service
3. Start zuul-service
4. Start the rest of the services 

### Client
Open the command line/Git Bash in the ng-ui project folder

Install the dependencies needed for the project

1. `npm install`

Serve and open the client-side application

2. `ng serve -o`