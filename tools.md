***
* MANAGE YOUR DOCKER ENVIRONMENTS WITH EASE
* https://portainer.io/
* https://portainer.io/install.html
* https://portainer.readthedocs.io/en/stable/
* http://localhost:9000/

DEPLOY PORTAINER
Use the following Docker commands to deploy Portainer:  
Note: the -v /var/run/docker.sock:/var/run/docker.sock option can be used in Linux environments only.
```
$ sudo docker volume create portainer_data
$ sudo docker run -d -p 9000:9000 -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer
```
```
$ sudo docker ps -a
$ sudo docker start 9c1580bba716 (containerID)
```
You'll just need to access the port 9000 of the Docker engine where portainer is running using your browser.   
Sample username password: `admin / password`.

### UI 

![](https://res.cloudinary.com/foodception/image/upload/v1540045590/Ggg.Github/Ggg.Docker/portainer.jpg)

***