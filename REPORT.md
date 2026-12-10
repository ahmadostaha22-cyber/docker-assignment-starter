# My Docker Assignment Report

Name: _AhmadOstah___________________

Repository URL: https://github.com/ahmadostaha22-cyber/docker-assignment-starter__________________

Use short sentences. Add the answers requested in the assignment PDF.
Keep passwords, tokens, and private keys out of this report.

## Mission 1 - First Container

Commands used:

docker images
docker run -d --name web-server -p 8080:80 nginx:alpine
docker ps
docker logs web-server
docker logs -f web-server
docker inspect web-server
docker exec -it web-server sh__________________

What happened:

I successfully started an Nginx container and accessed its welcome page at localhost:8080.____________________

What I learned:

Port mapping connects host port 8080 to container port 80. Containers share the host's Linux kernel, unlike virtual machines, which have their own kernel.____________________

Problem I faced:

The Nginx logs showed a 404 error for favicon.ico.____________________

How I fixed it:

_I inspected the logs and confirmed that the main page was working correctly. No configuration change was needed___________________

## Mission 2 - Build Your Own Image

Commands used:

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

What happened:

I created a Dockerfile for the Node.js application, built the first image and successfully ran it. After modifying message.txt, I built a second image and created a new container. The updated message appeared in the browser.____________________

What I learned:

- How to write a Dockerfile and build a Docker image.
- The difference between RUN and CMD.
- How Docker image layers and build cache work.
- How to use image tags to manage application versions.
- Changing a source file on the host does not automatically update an existing image or container.____________________

Problem I faced:

I initially used incorrect Dockerfile instructions and reversed the host and container ports in the Docker run command.____________________

How I fixed it:

I corrected the Dockerfile syntax, installed the dependencies using npm ci, and used the correct port mapping, 8080:3000. I rebuilt the image and created a new container to apply the updated message.____________________

## Mission 3 - Broken Port

Commands used:

docker ps

docker logs broken-app

docker stop broken-app

docker rm broken-app

docker run -d --name broken-app -p 8080:3000 devops-node-app:v2____________________

What happened:

The container was running, but the website was inaccessible because of incorrect port mapping.____________________

What I learned:

A running container does not necessarily mean the application is accessible.

Docker logs help identify the application’s listening port.

Port mapping follows the HOST_PORT:CONTAINER_PORT format.

Changing port mapping requires recreating the container, not rebuilding the image.____________________

Problem I faced:

_A running container does not necessarily mean the application is accessible.

Docker logs help identify the application’s listening port.

Port mapping follows the HOST_PORT:CONTAINER_PORT format.

Changing port mapping requires recreating the container, not rebuilding the image.

Problem I faced:

Docker was forwarding traffic to port 5000 inside the container, while the Node.js application was listening on port 3000.___________________

How I fixed it:

I stopped and removed the broken container, then created a new container with the correct port mapping, 8080:3000. The application became accessible through localhost:8080.____________________

## Mission 4 - Environment Variables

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

## Mission 5 - Docker Hub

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

## Mission 6 - Remote Deployment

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

## Mission 7 - Volumes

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

## Mission 8 - Docker Networking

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

## Mission 9 - Docker Compose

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
