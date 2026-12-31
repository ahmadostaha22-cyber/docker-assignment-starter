# My Docker Assignment Report

Name: _AhmadOstah___________________

Repository URL: https://github.com/ahmadostaha22-cyber/docker-assignment-starter__________________

Use short sentences. Add the answers requested in the assignment PDF.
Keep passwords, tokens, and private keys out of this report.

## Mission 1 - First Container

### Commands used:
```bash
docker images
docker run -d --name web-server -p 8080:80 nginx:alpine
docker ps
docker logs web-server
docker logs -f web-server
docker inspect web-server
docker exec -it web-server sh__________________
```
### What happened:

I successfully started an Nginx container and accessed its welcome page at localhost:8080.____________________

#### What I learned:

Port mapping connects host port 8080 to container port 80. Containers share the host's Linux kernel, unlike virtual machines, which have their own kernel.____________________

### Problem I faced:

The Nginx logs showed a 404 error for favicon.ico.____________________

### How I fixed it:

_I inspected the logs and confirmed that the main page was working correctly. No configuration change was needed___________________

## Mission 2 - Build Your Own Image

### Commands used:
``` bash
docker build -t devops-node-app:v1 .
docker images
docker image history devops-node-app:v1
docker run -d --name node-app -p 8080:3000 devops-node-app:v1
docker ps
docker logs node-app
docker stop node-app
docker build -t devops-node-app:v2 .
docker run -d --name node-app-v2 -p 8080:3000 devops-node-app:v2
docker logs node-app-v2____________________
```
### What happened:

I created a Dockerfile for the Node.js application, built the first image and successfully ran it. After modifying message.txt, I built a second image and created a new container. The updated message appeared in the browser.____________________

### What I learned:

- How to write a Dockerfile and build a Docker image.
- The difference between RUN and CMD.
- How Docker image layers and build cache work.
- How to use image tags to manage application versions.
- Changing a source file on the host does not automatically update an existing image or container.____________________

### Problem I faced:

I initially used incorrect Dockerfile instructions and reversed the host and container ports in the Docker run command.____________________

### How I fixed it:

I corrected the Dockerfile syntax, installed the dependencies using npm ci, and used the correct port mapping, 8080:3000. I rebuilt the image and created a new container to apply the updated message.____________________

## Mission 3 - Broken Port

### Commands used:
``` bash
docker ps

docker logs broken-app

docker stop broken-app

docker rm broken-app

docker run -d --name broken-app -p 8080:3000 devops-node-app:v2____________________
```
### What happened:

The container was running, but the website was inaccessible because of incorrect port mapping.____________________

### What I learned:

A running container does not necessarily mean the application is accessible.

Docker logs help identify the application’s listening port.

Port mapping follows the HOST_PORT:CONTAINER_PORT format.

Changing port mapping requires recreating the container, not rebuilding the image.____________________


### Problem I faced:

Docker was forwarding traffic to port 5000 inside the container, while the Node.js application was listening on port 3000.___________________

### How I fixed it:

I stopped and removed the broken container, then created a new container with the correct port mapping, 8080:3000. The application became accessible through localhost:8080.____________________

## Mission 4 - Environment Variables

Commands used:
```bash
docker run -d --name env-app -p 8082:3000 -e APP_MESSAGE="Hello from the Docker assignment" devops-node-app:v1

docker stop env-app

docker rm env-app

docker run -d -e APP_MESSAGE="Hello from Ahmad" --name env-app -p 8082:3000 devops-node-app:v1

docker exec env-app printenv APP_MESSAGE____________________
```
### What happened:

I ran the same Docker image with different environment variable values without rebuilding it.____________________

### What I learned:



_Environment variables allow me to configure an application at runtime. Different containers can use the same image with different configurations.___________________

### Problem I faced:

_I initially forgot to include the -e option and tried to check the environment variable outside the container.___________________

### How I fixed it:

I initially forgot to include the -e option and tried to check the environment variable outside the container.

### How I fixed it:

I recreated the container using the -e option and verified the environment variable inside the container using docker exec and printenv.____________________

## Mission 5 - Docker Hub

**Commands used:**
```bash
- `docker login`
- `docker tag devops-node-app:v1 ahmadostah/devops-node-app:v1`
- `docker images`
- `docker push ahmadostah/devops-node-app:v1`
```
### What happened:

I created a private Docker Hub repository, tagged my local image, and successfully pushed it to the registry.

### What I learned:

- The difference between a registry, repository, and tag.
- How to publish a Docker image to Docker Hub.
- Tagging an image creates another reference without duplicating its layers.

### Problem I faced:
The push failed because I entered an incorrect Docker Hub username.

### How I fixed it:

I corrected the image tag with the proper username and successfully pushed the image.

## Mission 6 - Remote Deployment

### Commands used:

```bash
ssh a7mad@192.168.122.120
sudo apt update
sudo apt install docker.io
sudo docker run --rm hello-world
sudo docker login
sudo docker pull ahmadostah/devops-node-app:v1
sudo docker run -d --name remote-app -p 8080:3000 ahmadostah/devops-node-app:v1
sudo docker ps
curl http://localhost:8080
sudo usermod -aG docker "$USER"
```

### What happened:

I connected to my Ubuntu VM through SSH, installed Docker, pulled my private image from Docker Hub, and successfully deployed and tested the application.

### What I learned:

A Docker registry allows developers and servers to share images. A server can download and run an existing image without rebuilding it or manually transferring the source code.

### Problem I faced:

I received a permission-denied error when running Docker commands and a pull error because I used an incorrect image reference.

### How I fixed it:

I corrected the image reference, added my user to the Docker group, and reconnected through SSH. I then verified that Docker commands worked without sudo.


## Mission 7 - The Volume Disaster

### Commands used:

```bash
docker run -d --name mongo-lab mongo:7
docker exec mongo-lab mongosh --quiet --eval 'db.getSiblingDB("devops").messages.insertOne({text:"keep-me"})'
docker exec mongo-lab mongosh --quiet --eval 'db.getSiblingDB("devops").messages.find().toArray()'
docker rm -fv mongo-lab
docker volume create mongo-data
docker volume ls
docker run -d --name mongo-lab -v mongo-data:/data/db mongo:7
docker inspect mongo-lab
```

### What happened:

The database record disappeared after removing and recreating the container with anonymous storage. After attaching a named volume, the original record survived container removal and recreation.

### What I learned:

Containers and volumes have separate lifecycles. Deleting a container does not delete its named volume. Reattaching the same volume allows a replacement container to access existing data.

### Problem I faced:

Database records were lost when the original container and its anonymous volumes were removed.

### How I fixed it:

I created a named volume called `mongo-data` and mounted it at `/data/db`. I verified that the original record survived after recreating the container.

## Mission 8 - Who Is localhost?

### Commands used:

```bash
docker compose up --build -d
docker compose ps
docker compose logs app
curl -i http://localhost:8081
docker compose up -d
docker compose logs --tail 20 app
```

### What happened:

Both containers were running, but the application failed to connect to PostgreSQL.

### What I learned:

Inside a container, localhost refers to that container itself. Containers on the same Docker network can communicate using service names. Using a service name is better than hard-coding an IP address because container IP addresses may change.

### Problem I faced:

The application attempted to connect to PostgreSQL using `localhost:5432`.

### How I fixed it:

I changed `DB_HOST` from `localhost` to `postgres` in `compose.yaml` and recreated the application container. The application successfully connected to PostgreSQL.

### Mission 9 - Compose the Stack

### Commands used:

```bash
cp .env.example .env
git check-ignore -v .env
docker compose config --quiet
docker compose up -d
docker compose ps
docker compose logs --tail 20
docker volume ls
docker compose down
docker compose up -d
docker compose exec postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT * FROM persistence_test;"'
```

### What happened:

I created a Docker Compose stack containing PostgreSQL and pgAdmin. I connected pgAdmin to PostgreSQL, inserted a test record, and verified that the record survived removing and recreating the stack.

### What I learned:

Docker Compose manages multiple services, networks, environment variables, ports, and volumes in one configuration file. Named volumes preserve database data independently of the container lifecycle. Services can communicate using their names through Docker's internal network.

### Problem I faced:

I encountered YAML syntax and indentation errors, an authentication error, and missing pgAdmin connection settings after recreating the stack.

### How I fixed it:

I corrected the YAML structure and authentication settings. I verified that PostgreSQL data remained in the named volume and registered the server again in pgAdmin.

## Bonus Mission

Commands used:

____________________

What happened:

____________________

What I learned:

____________________

Problem I faced:

____________________

How I fixed it:

____________________
