* https://docs.docker.com/compose/overview/
* Install Docker Compose
  * https://docs.docker.com/compose/install/
* Unix Permissions Calculator
  * http://permissions-calculator.org/

### install

```
$ sudo curl -L "https://github.com/docker/compose/releases/download/1.23.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```
```
$ sudo chmod +x /usr/local/bin/docker-compose
```
```
$ sudo docker-compose --version
```

Compose is a tool for defining and running multi-container Docker applications. 
With Compose, you use a YAML file to configure your application’s services. 
Then, with a single command, you create and start all the services from your configuration. 
To learn more about all the features of Compose, see the list of features.

**Compose works in all environments**: production, staging, development, testing, as well as CI workflows. 

Using Compose is basically a three-step process:

1. Define your app’s environment with a Dockerfile so it can be reproduced anywhere.
2. Define the services that make up your app in docker-compose.yml so they can be run together in an isolated environment.
3. Run docker-compose up and Compose starts and runs your entire app.

Compose has commands for managing the whole lifecycle of your application:

1. **Start, stop**, and rebuild services
1. View the **status of running services**
1. **Stream the log output** of running services
1. Run a **one-off command** on a service

### What’s the difference between up, run, and start?

#### docker-compose up
Typically, you want **docker-compose up**. 
Use up to start or restart all the services defined in a docker-compose.yml. 

In the default “attached” mode, you see all the logs from all the containers. In “detached” mode (-d), Compose exits after starting the containers, but the **containers continue to run in the background**.

#### docker-compose run
The **docker-compose run** command is for running “one-off” or “adhoc” tasks. It requires the service name you want to run and **only starts containers for services** that the running service depends on. Use run to run tests or perform an administrative task such as removing or adding data to a data volume container. The **run command acts like docker run -ti** in that it opens an interactive terminal to the container and returns an exit status matching the exit status of the process in the container.

#### docker-compose start
The **docker-compose start** command is **useful only to restart containers that were previously created**, but were stopped. **It never creates new containers.** 

***



