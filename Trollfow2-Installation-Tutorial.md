Welcome to the **TROLLFLOW2** Tutorial. 

In this wiki you can find all the information about how to set up a Trollflow2 operational environment all through the use of Docker containers.

1. The first step needed is to create a **Pytroll Base Image** or also known as building a Docker Image that contains a Python / Pytroll conda environment. 

Steps: 

a) Clone the Pytroll Docker files using Git 

   Nordsat option: 

`git clone https://github.com/nordsat/shared-docker-files.git` 

b) Edit **pytroll_base_image/build_dir/dockerfile_ubuntu** to indicate the Ubuntu base that we want to use 

`FROM ubuntu:latest`

c) Build the image in our unit 
-   `docker build -t pytroll_base_image -f build_dir/Dockerfile_ubuntu build_dir`

d) To verify that the image is working correctly we can execute `docker image ls` and we should get something similar to:

 `user@machine:~/meteosat/shared-docker-files$ docker image ls`


`REPOSITORY           TAG       IMAGE ID       CREATED      SIZE`

`pytroll_base_image   latest    252160da937e   9 days ago   471MB`

---

2. The second step is to build the proper **Trollflow2 Image**

We step into the **pytroll_base_image/trollflow2_full_image** and we execute the command:

- `docker build -t trollflow2 -f build_dir/Dockerfile_stable build_dir`

If we execute `docker image ls` we should get something similar to:

`user@machine:~/shared-docker-files$ docker image ls`

`REPOSITORY           TAG       IMAGE ID       CREATED      SIZE`

`trollflow2           latest    b59dcad1824c   9 days ago   1.85GB`

`pytroll_base_image   latest    252160da937e   9 days ago   471MB`

---

3. Start the **Trollflow2 Docker**

Once the container with both images has been created, we can proceed with setting the folder paths and running the image. 

Steps:

If you want to automatize the installation process you can follow the script provided in this Wiki (see attached image below). 


_Tutorial by @martabalague99_


