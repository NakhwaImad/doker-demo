\# Docker Flask Demo



\## Overview



This repository contains a beginner-friendly DevOps demonstration that explains \*\*Docker and containerization\*\* using a simple Python Flask application.



The goal of this project is to show \*\*why Docker exists\*\*, how a \*\*Dockerfile is written\*\*, and how an application can be packaged into a container and run consistently across different environments.



This project was created as part of a DevOps internship assignment and is intentionally kept simple to focus on \*\*fundamentals rather than complexity\*\*.



---



\## What This Project Demonstrates



\* Understanding the problem Docker solves (environment inconsistency)

\* Writing a basic Dockerfile

\* Building a Docker image

\* Running a container locally

\* Exposing an application port

\* Basic DevOps-style troubleshooting using logs



---



\## Project Structure



```

.

├── app.py        # Simple Flask application

├── Dockerfile    # Docker instructions to build the image

└── README.md     # Project documentation

```



---



\## Prerequisites



To run this project locally, you need:



\* Docker Desktop installed

\* Docker running in Linux container mode



---



\## Application Details



The application is a minimal Flask web server that exposes a single endpoint:



\* \*\*URL:\*\* `/`

\* \*\*Response:\*\* `Hello from Docker!`



The server listens on port \*\*5000\*\* inside the container.



---



\## How to Build and Run



\### Step 1: Build the Docker Image



```bash

docker build -t flask-demo .

```



This command builds a Docker image using the Dockerfile in the current directory.



---



\### Step 2: Run the Docker Container



```bash

docker run -p 5000:5000 flask-demo

```



This command:



\* Starts the container

\* Maps container port 5000 to host port 5000



---



\### Step 3: Access the Application



Open your browser and visit:



```

http://localhost:5000

```



You should see:



```

Hello from Docker!

```



---



\## Why Docker Is Used in DevOps



Docker allows applications to be packaged along with their dependencies, ensuring that they run the same way in:



\* Development

\* Testing

\* Staging

\* Production



This consistency reduces deployment issues and makes Docker a core component of modern DevOps and CI/CD workflows.



---



\## Notes



\* This project is intentionally minimal to focus on Docker fundamentals

\* No external databases or services are used

\* Ideal for beginners learning DevOps and containerization concepts



---





