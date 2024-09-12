# (Work In Progress)
After finishing the [installation of pfd-parallel in the docker](https://github.com/singular-gpispace/pfd-parallel/wiki/Installation-of-pfd%E2%80%90parallel-via-downloading-a-Docker-image), we are ready to actually use the pfd-parallel via docker.  Before we start, you probably have prepared your computational files in some directory, which is certainly not inside the docker. One can just mount this working directory into the docker container, it will allow the docker container to modify this directory in real-time. 

We can start a new container from the image where the pfd-parallel is installed: 

```bash
docker run -it -v <local-working-directory>:<directory-in-container> --hostname <hostname> --user <usrname> ubuntu-for-pfd -e USER=<username>
```

In this line, we use the option `-v` to mount a local working directory into the docker container and specify its path as `<directory-in-container>`, we also set up the hostname and username, which is necessary for the ssh service. Additionally, the environment variable `USER` should be set as the `<username>` to make the ssh service work properly. Alternatively, this can be set by `export USER=$(whoami)` after we login the docker container. Note that running this line may take a while. 

After login, one shall set up the ssh service as instructed in [this page](https://github.com/singular-gpispace/pfd-parallel/wiki/Installation-of-pfd%E2%80%90parallel-using-Spack), and make sure that you can ssh to the localhost without password:

```bash
ssh localhost
```

After that, one can try the included example as shown in [this page](https://github.com/singular-gpispace/pfd-parallel/wiki/How-to-use-pfd%E2%80%90parallel) or run their own scripts. 

