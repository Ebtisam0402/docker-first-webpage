# Docker First Webpage

This project demonstrates how to containerize a simple HTML webpage using Docker and Nginx.

## Build

docker build -t my-web-app .

## Run

docker run -d -p 8081:80 --name local-web-container my-web-app