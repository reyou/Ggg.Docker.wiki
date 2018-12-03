* https://medium.freecodecamp.org/an-introduction-to-docker-tags-9b5395636c2a
* https://container-solutions.com/tagging-docker-images-the-right-way/
* https://medium.com/@mccode/the-misunderstood-docker-tag-latest-af3babfd6375

> “**latest**” simply means “**the last build/tag that ran without a specific tag/version specified**”.

> If you are shipping Docker images to a production environment, you should just ignore the latest tag. **Don’t use it. Don’t be tempted by it**. It’s easy to look at it and think that your deployment script should just pull “latest” and your build process will ensure that’s valid. It takes a lot of discipline to make that work. Just version your tags. Every time.



When building an image, we use the following command:
```
$ docker build -t username/image_name:tag_name .
```
We tell the Docker daemon to **fetch the Docker file present in the current directory** (that’s what the . at the end does). Next, we tell the Docker daemon to **build the image and give it the specified tag**. 
If you run **docker images**, you should see an image whose repository is **username/image_name** and tag is **tag_name**.

Your image can be named anything you want. For the public Docker registry, **you’re restricted to a two level hierarchy while naming images**. For example, your image **cannot have the name a/b/c:1**.   
This restriction usually doesn’t exist in **private registries**.

### Explicitly tagging an image through the tag command.
```
$ docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
$ docker tag mylocalimage mydockerusername/dotnetexample:core2
```
This command just creates an alias (a reference) by the name of the TARGET_IMAGE that refers to the SOURCE_IMAGE. 
That’s all it does. It’s like **assigning an existing image another name to refer to it**. Notice how the tag is specified as optional here as well, by the [:TAG] .

Whenever an image is tagged without an explicit tag, it’s given the **latest** tag by default.
