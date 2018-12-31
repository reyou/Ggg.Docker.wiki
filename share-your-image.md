* Title:	Docker Hub
  * Url:	https://hub.docker.com/u/aozdemir


A registry is a **collection of repositories**, and a **repository is a collection of images—sort of like a GitHub repository**, except the code is already built. An account on a registry can create many repositories. The docker CLI uses Docker’s public registry by default.

```
$ sudo docker login

Login with your Docker ID to push and pull images from Docker Hub. 
If you don't have a Docker ID, head over to https://hub.docker.com to create one.
Username: gggUserName
Password: 
WARNING! Your password will be stored unencrypted in 
/home/gggUser/.docker/config.json.

Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store

Login Succeeded
```
The notation for associating a local image with a repository on a registry is **username/repository:tag**. **The tag is optional, but recommended**, since it is the mechanism that registries use to give Docker images a version. Give the repository and tag meaningful names for the context, such as **get-started:part2**. This puts the image in the **get-started repository** and **tag it as part2**.

Here **friendlyhello** is updated image name on local. We will push this to remote.
```
$ sudo docker login
$ sudo docker build -t friendlyhello .
$ sudo docker tag friendlyhello aozdemir/get-started:part2
Upload your tagged image to the repository:
$ sudo docker push aozdemir/get-started:part2

Pull and run the image from the remote repository:
$ sudo docker run -p 4000:80 aozdemir/get-started:part2
Or stack deploy:
$ sudo docker stack deploy -c docker-compose.yml getstartedlab
```

### sudo docker tag --help
```
Usage:	docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]

Create a tag TARGET_IMAGE that refers to SOURCE_IMAGE
```
