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