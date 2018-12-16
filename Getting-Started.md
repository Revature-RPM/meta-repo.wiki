# Getting `meta`

Execute the command: `npm i -g meta`. This will globally install the `meta` NPM package and allow you to execute `meta` commands within a properly configured meta-repository directory.

For information on `meta`, visit the [NPM website](https://www.npmjs.com/package/meta)

# Pulling the repositories

1) With `meta` installed and within a directory setup for the RPM application, execute the Git command `git clone https://github.com/Revature-RPM/meta-repo`. This will pull the `meta-repo` which contains a `.meta` file that will allow you to execute `meta` commands.

2) Navigate into the cloned `meta-repo` folder and execute the `meta` command: `meta git update`. This will clone all of the repositories specified within the `.meta` file into the current directory.

3) Execute this command in all service directories (does not work as a `meta` command): `git update-index --assume-unchanged src/main/resources/bootstrap.yml`. This will allow you to make changes to the `bootstrap.yml` (for the purpose of running services locally), without having to worry about accidentally committing the commented out file. The `config-service` and `configuration-repo` directories, will not need this command.

After following these steps, you will see that you have all of the RPM microservice repositories within the current directory. From the `meta-repo` directory you can execute meta commands, in order to execute the same Git command across all of the repositories. Useful commands include: `meta git checkout <branch-name>` and `meta git pull`.

Avoid using commands like `meta git add`, `meta git commit`, or `meta git push` as it is rarely in accordance with good Gitflow practices to have multiple commits you'd like to make all at once across multiple repositories within a single MSE.

# Options on running the MSE

There are a few options for running this MSE:

1) Run only the business microservices (`project-service` and `auth-service`) and have them fetch their configuration from the deployed configuration service, which will have them become additional nodes with the deployed MSE for the development environment.

2) Run the business microservices and the gateway service locally, while registering with the deployed discovery service.

3) Run all services locally.

The simpler of these two is the first option, which requires only that you pull the repositories down, checkout the `dev` branch and run the `project-service` and `auth-service`. 

In order to run services within the MSE locally, you will need to comment out the `bootstrap.yml` files for all of the services you want to run locally. Then create an `application.yml` which configures the application in what ever way you wish. You may choose to use the configuration files found within the [configuration-repo](https://github.com/Revature-RPM/configuration-repo) as a template.

# Environment Variables

If you choose to deploy services locally you will need to set up some system environment variables in order to successfully deploy the `auth-service`, `project-service`, and `zuul-service`. The value for **RPM_JWT_SECRET** is leveraged by both the `auth-service` and `zuul-service`. The value provided here is __NOT__ the value in the development environment. This means that JWTs obtained from a locally deployed service will not be valid when communicating with the deployed MSE.

**RPM_JWT_SECRET**: local-deploy

**RPM_AWS_ACCESS_KEY**: See your trainer for this value

**RPM_AWS_SECRET_ACCESS_KEY**: See your trainer for this value