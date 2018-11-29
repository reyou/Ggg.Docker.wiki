* https://www.youtube.com/watch?v=sg9wNcdMhbU
* https://docs.docker.com/engine/swarm/
* https://thenewstack.io/kubernetes-vs-docker-swarm-whats-the-difference/
* https://www.aquasec.com/wiki/display/containers/Docker+Swarm+101
* https://platform9.com/blog/kubernetes-docker-swarm-compared/ 

Docker Swarm is a **clustering and scheduling tool for Docker containers**. With Swarm, IT administrators and developers can establish and manage a cluster of Docker nodes **as a single virtual system**.

```
sudo docker swarm --help

Usage:	docker swarm COMMAND

Manage Swarm

Commands:
  ca          Display and rotate the root CA
  init        Initialize a swarm
  join        Join a swarm as a node and/or manager
  join-token  Manage join tokens
  leave       Leave the swarm
  unlock      Unlock swarm
  unlock-key  Manage the unlock key
  update      Update the swarm

Run 'docker swarm COMMAND --help' for more information on a command.
```
**Enabling swarm mode instantly makes the current machine a swarm manager**. 
From then on, Docker runs the commands you execute on the swarm you’re managing, rather than just on the current machine.

![](https://i.imgur.com/STpkBhD.png)
![](https://i.imgur.com/VXITAjU.png)