\# Dockerized Go Application



This is a simple Go application dockerized for the Distributed Systems assignment.



\## Go Application



The application is a basic HTTP server that responds with a greeting message.



\## Docker Hub Image



The Docker image has been built and pushed to Docker Hub. You can pull and run it using:



```bash

docker pull nadaroshdy07/docker-go-app:latest

docker run -p 8080:8080 nadaroshdy07/docker-go-app:latest

&nbsp; 



go build -o main .

./main



docker-go-app/

├── main.go       # Go source code

├── Dockerfile    # Docker build instructions

└── README.md     # Project documentation



