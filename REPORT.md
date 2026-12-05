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

____________________

What happened:

____________________

What I learned:

____________________

Problem I faced:

____________________

How I fixed it:

____________________

## Mission 3 - Broken Port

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
