### docker build

Build an image from a Dockerfile

* Title:	docker build | Docker Documentation
  * Url:	https://docs.docker.com/engine/reference/commandline/build/

Sample: 
```
$sudo docker build -t friendlyhello .
```
```
Usage:	docker build [OPTIONS] PATH | URL | -

Build an image from a Dockerfile

Options:
      --add-host list           Add a custom host-to-IP mapping (host:ip)
      --build-arg list          Set build-time variables
      --cache-from strings      Images to consider as cache sources
      --cgroup-parent string    Optional parent cgroup for the container
      --compress                Compress the build context using gzip
      --cpu-period int          Limit the CPU CFS (Completely Fair
                                Scheduler) period
      --cpu-quota int           Limit the CPU CFS (Completely Fair
                                Scheduler) quota
  -c, --cpu-shares int          CPU shares (relative weight)
      --cpuset-cpus string      CPUs in which to allow execution (0-3, 0,1)
      --cpuset-mems string      MEMs in which to allow execution (0-3, 0,1)
      --disable-content-trust   Skip image verification (default true)
  -f, --file string             Name of the Dockerfile (Default is
                                'PATH/Dockerfile')
      --force-rm                Always remove intermediate containers
      --iidfile string          Write the image ID to the file
      --isolation string        Container isolation technology
      --label list              Set metadata for an image
  -m, --memory bytes            Memory limit
      --memory-swap bytes       Swap limit equal to memory plus swap:
                                '-1' to enable unlimited swap
      --network string          Set the networking mode for the RUN
                                instructions during build (default "default")
      --no-cache                Do not use cache when building the image
      --pull                    Always attempt to pull a newer version of
                                the image
  -q, --quiet                   Suppress the build output and print image
                                ID on success
      --rm                      Remove intermediate containers after a
                                successful build (default true)
      --security-opt strings    Security options
      --shm-size bytes          Size of /dev/shm
  -t, --tag list                Name and optionally a tag in the
                                'name:tag' format
      --target string           Set the target build stage to build.
      --ulimit ulimit           Ulimit options (default [])

```
***

Traditionally, the Dockerfile is called **Dockerfile** and located in the root of the context. You use the -f flag with docker build to point to a Dockerfile anywhere in your file system.
```
$ docker build -f /path/to/a/Dockerfile .
```

You can specify a repository and **tag** at which to save the new image if the build succeeds:
```
$ docker build -t shykes/myapp .
```

**To tag the image into multiple repositories** after the build, add multiple -t parameters when you run the build command:
```
$ docker build -t shykes/myapp:1.0.2 -t shykes/myapp:latest .
```

Whenever possible, Docker will **re-use the intermediate images (cache),** to accelerate the docker build process significantly. This is indicated by the Using cache message in the console output. 
