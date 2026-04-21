# definiton
Docker is a platform that enables developers to build, package, and run applications in lightweight, portable containers that include the application code, runtime, system tools, libraries, and dependencies.

These containers run in isolated environments on a shared operating system, ensuring the application behaves consistently across development, testing, and production. Docker uses images as reusable blueprints to create containers, allowing fast deployment, scalability, and efficient resource usage compared to traditional virtual machines.



# for building docker image
docker build -t my-docker .
here -t is used as the tag to give name for your image
my-docker is the name of image
. indicates the current folder



# for running the docker image
docker run -it ubuntu
Here ubuntu is the pre defined docker image from docker hub, docker hub is like the github for registered docker images
"-it" is used for intellectual mode


for running our custom docker image
docker run -p 3000:3000 my-docker
here -p is used for port mapping <host_port>:<container_port>


docker run -p 3000:3000 -e PORT=3000 my-docker
Here my-docker is the image name and we are sending environment variables at the time of running our docker image



# docker container bash
docker exec -it <container_id> bash
after creating the docker file in our current folder, if you run the above command 
you will enter your container and then if you do ls, you will be able to see all the files and folders of container and the files that you have copied


# run docker image in others laptop
1. create an account on docker hub
2. In your terminal, login docker and generate pass phrase
pass init <pass_key>
docker login
3. then push the docker image to docker hub
docker push <docker_username>/<docker_image>:latest
4. now in another laptop, try to pull the docker image, sometimes while running the image on mac book, you need to give the platform
docker pull <docker_username>/<docker_image>:latest
5. now run this docker image
we need to do port mapping and give env if any
docker run -p 3000:3000 -e PORT=3000 <docker_username>/<docker_image>:latest