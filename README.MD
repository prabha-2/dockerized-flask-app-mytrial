# Dockerized Flask Application

## Overview
This project shows how to containerize a Python Flask web application using Docker.
The application runs inside a Docker container to ensure a consistent runtime environment.

## Tech Stack
- Python
- Flask
- Docker

## Application Details
- The Flask app runs on port 5000 inside the Docker container.
- The container port is mapped to a different host port to avoid conflicts.

## Build Docker Image
Run this command from the project root directory:

docker build -t dockerized-flask-app .

## Run Docker Container
Run the container with port mapping:

docker run -p 5001:5000 dockerized-flask-app

## Access Application
Access the application at 

http://localhost:5001

after running the container.

