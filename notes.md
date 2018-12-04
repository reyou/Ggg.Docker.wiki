### Specifying durations

Some configuration options, such as the interval and timeout sub-options for check, accept a duration as a string in a format that looks like this:
```
2.5s
10s
1m30s
2h32m
5h34m56s
```

The supported units are us, ms, s, m and h.

### Specifying byte values

Some configuration options, such as the shm_size sub-option for build, accept a byte value as a string in a format that looks like this:

```
2b
1024kb
2048k
300m
1gb
```

### LABELS
* https://docs.docker.com/compose/compose-file/#labels

It’s **recommended** that you use **reverse-DNS notation** to prevent your labels from conflicting with those used by other software.

```
build:
  context: .
  labels:
    com.example.description: "Accounting webapp"
    com.example.department: "Finance"
    com.example.label-with-empty-value: ""


build:
  context: .
  labels:
    - "com.example.description=Accounting webapp"
    - "com.example.department=Finance"
    - "com.example.label-with-empty-value"
```

### HEALTHCHECK

The HEALTHCHECK instruction has two forms:

1. HEALTHCHECK [OPTIONS] CMD command (check container health by running a command inside the container)
1. HEALTHCHECK NONE (disable any healthcheck inherited from the base image)

The HEALTHCHECK instruction tells Docker how to test a container to check that it is still working. This can detect cases such as a web server that is stuck in an infinite loop and unable to handle new connections, even though the server process is still running.

The options that can appear before CMD are:
```
--interval=DURATION (default: 30s)
--timeout=DURATION (default: 30s)
--start-period=DURATION (default: 0s)
--retries=N (default: 3)
```

**The command’s exit status indicates the health status of the container**. The possible values are:

```
0: success - the container is healthy and ready for use
1: unhealthy - the container is not working correctly
2: reserved - do not use this exit code
```

For example, to check every five minutes or so that a web-server is able to serve the site’s main page within three seconds:

```
HEALTHCHECK --interval=5m --timeout=3s \
  CMD curl -f http://localhost/ || exit 1
```

### ARG

Warning: It is not recommended to use build-time variables for passing secrets like github keys, user credentials etc. Build-time variable values are visible to any user of the image with the docker history command.
  * https://docs.docker.com/engine/reference/builder/#arg

### EXPOSE

The EXPOSE instruction **does not actually publish the port**. It functions as a **type of documentation between the person who builds the image and the person who runs the container**, about which ports are intended to be published. To actually publish the port when running the container, use the -p flag on docker run to publish and map one or more ports, or the -P flag to publish all exposed ports and map them to high-order ports.

By default, EXPOSE assumes TCP. You can also specify UDP:

```
EXPOSE 80/tcp
EXPOSE 80/udp
```

Regardless of the EXPOSE settings, you can override them at runtime by using the -p flag. For example
```
$ docker run -p 80:80/tcp -p 80:80/udp ...
```

### Docker RUN vs CMD vs ENTRYPOINT

* http://goinbigdata.com/docker-run-vs-cmd-vs-entrypoint/

1. RUN executes command(s) in a **new layer and creates a new image**. E.g., it is often used for installing software packages.
1. CMD sets **default command and/or parameters**, which can be overwritten from command line when docker container runs.
1. ENTRYPOINT configures a container that **will run as an executable**.

Don’t confuse RUN with CMD. **RUN actually runs a command and commits the result**; **CMD does not execute anything at build time**, but specifies the intended command for the image.

### Create a base image
* https://docs.docker.com/develop/develop-images/baseimages/  
While scratch appears in Docker’s repository on the hub, **you can’t pull it, run it, or tag any image with the name scratch**. Instead, you can refer to it in your Dockerfile. For example, to create a minimal container using scratch:

```
FROM scratch
ADD hello /
CMD ["/hello"]
```

you can build this Docker image using this docker build command:

`$ sudo docker build --tag hello .`


### volume

The VOLUME instruction should be used to expose any **database storage area**, configuration storage, or files/folders created by your docker container. You are **strongly encouraged to use VOLUME for any mutable** and/or user-serviceable parts of your image.

This Dockerfile results in an image that causes docker run to create a new mount point at /myvol and copy the greeting file into the newly created volume.

```
FROM ubuntu
RUN mkdir /myvol
RUN echo "hello world" > /myvol/greeting
VOLUME /myvol
```

![](https://i.imgur.com/apuLRJn.png)

### cmd and entrypoint

* https://medium.freecodecamp.org/docker-entrypoint-cmd-dockerfile-best-practices-abc591c30e21
* https://blog.codeship.com/understanding-dockers-cmd-and-entrypoint-instructions/

#### Use best practices
Docker recommends **using ENTRYPOINT to set the image’s main command**, and then **using CMD as the default flags**. Here is an example Dockerfile that uses both instructions.

When using ENTRYPOINT and CMD together **it's important that you always use the exec form of both instructions**. Trying to use the shell form, or **mixing-and-matching the shell and exec forms will almost never give you the result you want**.

The CMD instruction has three forms:

1. CMD ["executable","param1","param2"] (exec form, this is the preferred form)
1. CMD ["param1","param2"] (as default parameters to ENTRYPOINT)
1. CMD command param1 param2 (shell form)

```
FROM ubuntu
ENTRYPOINT ["top", "-b"]
CMD ["-c"]
```

Both CMD and ENTRYPOINT instructions define what command gets executed when running a container. There are few rules that describe how they interact.

1. Dockerfiles should specify **at least one of CMD or ENTRYPOINT commands**.
1. **ENTRYPOINT** should be defined when using the container as an **executable**.
1. **CMD** should be used as a way of defining **default arguments for an ENTRYPOINT** command or for executing an **ad-hoc command** in a container.
1. **CMD will be overridden** when running the container with alternative arguments.

There can only be one CMD instruction in a Dockerfile. If you list more than one CMD, then only the **last CMD will take effect**.

**Entrypoint** sets the command and parameters that will be executed first when a **container is run**.

The **exec form** is where you specify commands and arguments as a JSON array. This means you need to use double quotes rather than single quotes. 

```
ENTRYPOINT ["executable", "param1", "param2"]
```

Using this syntax, Docker will not use a command shell, which means that normal shell processing does not happen. If you need **shell processing** features, then you can start the JSON array with the shell command.

```
ENTRYPOINT [ "sh", "-c", "echo $HOME" ]
```

Below, once you run `$ sudo docker run gggimage`, then first **ENTRYPOINT** command will run, and then **CMD** will run.

```
COPY ./docker-entrypoint.sh /
ENTRYPOINT ["/docker-entrypoint.sh"]
CMD ["postgres"]
```

#### Overriding CMD
You can override the commands specified by CMD when you run a container.

`$ sudo docker run rails_app rails console`

If the user specifies arguments to docker run, then they will override the default specified in CMD.

### add or copy

* https://nickjanetakis.com/blog/docker-tip-2-the-difference-between-copy-and-add-in-a-dockerile

Sometimes you see COPY or ADD being used in a Dockerfile, **but 99% of the time you should be using COPY**, here's why.
COPY and ADD are both Dockerfile instructions that serve similar purposes. They let you copy files from a specific location into a Docker image.


For example:

```
COPY requirements.txt /tmp/
RUN pip install --requirement /tmp/requirements.txt
COPY . /tmp/
```

Results in fewer (smaller number) cache invalidations for the RUN step, than if you put the `COPY . /tmp/` before it.

Because **image size matters**, using **ADD** to fetch packages from remote URLs is **strongly discouraged**; you should use **curl or wget instead**. That way you can delete the files you no longer need after they’ve been extracted and you don’t have to add another layer in your image. For example, you should **avoid doing things like**:

```
ADD http://example.com/big.tar.xz /usr/src/things/
RUN tar -xJf /usr/src/things/big.tar.xz -C /usr/src/things
RUN make -C /usr/src/things all
```

And instead, do something like:

```
RUN mkdir -p /usr/src/things \
    && curl -SL http://example.com/big.tar.xz \
    | tar -xJC /usr/src/things \
    && make -C /usr/src/things all
```

#### Differences in development and production environments

![](https://i.imgur.com/f07Qa0E.png)

When you check a change into source control or create a pull request, use Docker Cloud or **another CI/CD pipeline to automatically build and tag a Docker image and test it**. Docker Cloud can also deploy tested apps straight into production.

***

https://docs.docker.com/develop/dev-best-practices

**Avoid storing application data in your container’s writable layer** using storage drivers. This increases the size of your container and is less efficient from an I/O perspective than using volumes or bind mounts.
Instead, **store data using volumes**.

***

When building images, **always tag them with useful tags which codify version information**, intended destination (**prod or test, for instance**), stability, or other information that is useful when deploying the application in different environments. **Do not rely on the automatically-created latest tag**.

***

Docker Engine uses **namespaces** such as the following on Linux:

1. The pid namespace: Process isolation (PID: Process ID).
1. The net namespace: Managing network interfaces (NET: Networking).
1. The ipc namespace: Managing access to IPC resources (IPC: InterProcess Communication).
1. The mnt namespace: Managing filesystem mount points (MNT: Mount).
1. The uts namespace: Isolating kernel and version identifiers. (UTS: Unix Timesharing System).

**Services allow you to scale containers across multiple Docker daemons**, which **all work together as a swarm** with multiple managers and workers. 

**Each member of a swarm is a Docker daemon, and the daemons all communicate using the Docker API**. 

A service allows you to define the desired state, such as the number of replicas of the service that must be available at any given time. **By default, the service is load-balanced across all worker nodes**. To the consumer, the Docker service appears to be a single application. 

When you use the **docker pull** or **docker run** commands, the required images are pulled from your configured registry. When you use the docker push command, your image is pushed to your configured registry.

A Docker registry stores Docker images. **Docker Hub and Docker Cloud are public registries** that anyone can use, and Docker is configured to look for images on **Docker Hub by default**. You can even run your own private registry. If you use Docker Datacenter (DDC), it includes Docker Trusted Registry (DTR).

The Docker client (docker) is the primary way that many Docker users interact with Docker. When you use commands such as **docker run**, the client sends these commands to **dockerd**, which carries them out. The docker command uses the Docker API. **The Docker client can communicate with more than one daemon**.

A daemon can also communicate with other daemons to manage Docker services.

Docker uses a client-server architecture. The Docker client talks to the **Docker daemon, which does the heavy lifting of building, running, and distributing your Docker containers**. The Docker client and daemon can run on the same system, or you can connect a Docker client to a remote Docker daemon. The Docker client and daemon communicate using a REST API, over UNIX sockets or a network interface.

Docker Engine is a client-server application with these major components:
* A server which is a type of long-running program called a daemon process (the dockerd command).
* A REST API which specifies interfaces that programs can use to talk to the daemon and instruct it what to do.
* A command line interface (CLI) client (the docker command).

![](https://docs.docker.com/engine/images/engine-components-flow.png)

Together, this is creating a “source of truth” in your host’s physical filesystem for the Redis data. Without this, Redis would store its data in /data inside the container’s filesystem, which would get wiped out if that container were ever redeployed.

![](https://i.imgur.com/rQhwsh9.png)

Here in part 5, you reach the **top of the hierarchy of distributed applications: the stack**. A **stack is a group of interrelated services that share dependencies, and can be orchestrated and scaled together**. A single stack is capable of defining and coordinating the functionality of an entire application (though very complex applications may want to use multiple stacks).

**Ports 2377 and 2376**

Always run docker swarm init and docker swarm join with **port 2377** (the swarm management port), or no port at all and let it take the default.

The machine IP addresses returned by docker-machine ls include **port 2376**, which is the Docker daemon port. **Do not use this port** or you may experience errors.

**Enabling swarm mode instantly makes the current machine a swarm manager**. From then on, Docker runs the commands you execute on the swarm you’re managing, rather than just on the current machine.

Here in part 4, you deploy this application onto a cluster, running it on **multiple machines**. Multi-container, multi-machine applications are made possible by joining multiple machines into a “Dockerized” cluster called a **swarm**.

A swarm is a **group of machines that are running Docker and joined into a cluster**. After that has happened, you continue to run the Docker commands you’re used to, but now they are executed on a cluster by a **swarm manager**. The machines in a swarm can be physical or virtual. After joining a swarm, they are referred to as nodes.

A **single container running in a service is called a task**. Tasks are given unique IDs that numerically increment, up to the number of replicas you defined in docker-compose.yml. 

A **docker-compose.yml** file is a YAML file that defines **how Docker containers should behave in production**.

In a distributed application, different pieces of the app are called “services.” For example, if you imagine a video sharing site, it probably includes **a service for storing application data** in a database, a **service for video trans-coding in the background** after a user uploads something, **a service for the front-end**, and so on.

**Services are really just “containers in production.”** A service only runs one image, but it codifies the way that image runs—what ports it should use, how many replicas of the container should run so the service has the capacity it needs, and so on. Scaling a service changes the number of container instances running that piece of software, assigning more computing resources to the service in the process.


Here is a list of the basic Docker commands from this page, and some related ones if you’d like to explore a bit before moving on.

```
docker build -t friendlyhello .  # Create image using this directory's Dockerfile
docker run -p 4000:80 friendlyhello  # Run "friendlyname" mapping port 4000 to 80
docker run -d -p 4000:80 friendlyhello         # Same thing, but in detached mode
docker container ls                                # List all running containers
docker container ls -a             # List all containers, even those not running
docker container stop <hash>           # Gracefully stop the specified container
docker container kill <hash>         # Force shutdown of the specified container
docker container rm <hash>        # Remove specified container from this machine
docker container rm $(docker container ls -a -q)         # Remove all containers
docker image ls -a                             # List all images on this machine
docker image rm <image id>            # Remove specified image from this machine
docker image rm $(docker image ls -a -q)   # Remove all images from this machine
docker login             # Log in this CLI session using your Docker credentials
docker tag <image> username/repository:tag  # Tag <image> for upload to registry
docker push username/repository:tag            # Upload tagged image to registry
docker run username/repository:tag                   # Run image from a registry
```

**restart the docker service**  
`$ sudo service docker restart`
