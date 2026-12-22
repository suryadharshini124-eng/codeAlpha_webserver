# codeAlpha_webserver
webserver using docker-code alpha task 4
CodeAlpha Task 4 – Web Server Using Docker

Project Overview

This project demonstrates how to deploy a simple web server using Docker.

Technologies Used

- Docker
- Nginx
- HTML
- Notepad
- Windows Command Prompt

Implementation

1. Created an HTML webpage.
2. Created a Dockerfile.
3. Built a Docker image.
4. Ran an Nginx web server inside a Docker container.
5. Accessed the website using localhost:8080.

Docker Commands

docker build -t my-webserver .
docker run -d -p 8080:80 --name my-container my-webserver
docker ps

Result

Successfully deployed a web server using Docker.

Internship: CodeAlpha DevOps Internship
Task: Task 4 – Web Server Using Docker
