# Spin up the Microservices for the RPM application

## Getting `meta`

Executing the command: `npm i -g meta` will globally install the `meta` NPM package and allow you to execute `meta` commands within a properly configured meta-repository directory.

For information on `meta`, visit the [NPM website](https://www.npmjs.com/package/meta)
## Step by Step

1. Open Git Bash
2. Execute the command: `npm i -g meta`
3. Set up a NEW directory for the `meta-repo`
4. Navigate into the newly created directory 
5. Execute the command: `git clone https://github.com/Revature-RPM/meta-repo`
> This will pull the `meta-repo` which contains a `.meta` file that will allow you to execute `meta` commands.
6. Navigate into the newly cloned `meta-repo` folder
7. Execute the command: `meta git update`
> This will clone all of the repositories specified within the `.meta` file into the current directory.
8. Open a new workspace in `STS`

> In STS > navigate to `File` at the top of `STS` > Navigate to `Open Projects from File System` > Navigate to `Directory` > Select `meta-repo` folder > Import the `auth-service`, `config-service`, `eureka-service`, `project-service`, and `zuul-service` > Finish (wait until the services are fully loaded before proceeding)

9. In the Package Explorer 
> Navigate to `project-service` > Navigate into `src/main/resources` > Create a new file named: `credentials.properties` > keep the file empty

10. In the Boot Dashboard 
> Right-click `project-service` > `Open Config` > Navigate to the `Environment Variables` tab (you may need to extend the tab to see all of the options) > Click the `New..` button > In the `New Environment Variable` window enter in.. > Name: `BUCKET_REGION` > Value: `east2` > Apply & close

11. In the Boot Dashboard 
> Right-click `config-service` > `Open Config` > `Spring Boot` tab > `Profile` > manually type in: `local` > Apply & close
    
12. In the Boot Dashboard, Spin up the microservices in the order below:
> `config-service` > `eureka-service` > `zuul-service` > `auth-service` > `project-service`

13. End

**NOTE:** The current implementation does not require the `config-service`, the other services are configured to pull from an instance of the `config-service` running on a remote elastic beanstalk instance. However, the local `config-service` will still be needed if the remote instance goes down. If a local instance is needed, the uri in the `src/main/resources/bootstrap.yml` of each of the other ervices must be changed to point to `http://localhost:8888`.

## Git overview
For traversing the services in Git use the commands such as: `git checkout -b <branch-name>`, `git pull`, and `git push`.

Avoid using commands like `meta git add`, `meta git commit`, or `meta git push` as it is rarely following good Gitflow practices to have multiple commits you'd like to make all at once across multiple repositories within a single MSE.