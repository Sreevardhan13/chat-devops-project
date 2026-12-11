# Real-Time Chat Application – DevOps & Cloud Deployment

A real-time web-based chat application built using **Node.js, Express.js, and Socket.IO**, with JWT-based authentication. The application is containerized using Docker and deployed on AWS EC2 through a Jenkins CI/CD pipeline integrated with GitHub and Docker Hub.

## Project Overview

This project demonstrates the integration of application development, containerization, continuous integration, continuous deployment, and cloud infrastructure.

Users can register, log in, and communicate with other connected users through real-time messaging. The application is deployed as a Docker container on an AWS EC2 instance.

## Features

- **User Registration:** Allows new users to create an account.
- **User Login:** Authenticates users using username and password.
- **Password Security:** Uses bcrypt to hash passwords.
- **JWT Authentication:** Generates and verifies JSON Web Tokens.
- **Real-Time Messaging:** Uses Socket.IO for instant communication.
- **Docker Containerization:** Packages the application and its dependencies into a Docker image.
- **Jenkins CI/CD:** Automates the build, image tagging, pushing, and deployment process.
- **Docker Hub Integration:** Stores and distributes Docker images.
- **AWS EC2 Deployment:** Hosts the containerized application in the cloud.
- **Terraform:** Supports infrastructure provisioning using Infrastructure as Code.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, Express.js |
| Real-Time Communication | Socket.IO |
| Authentication | JWT, bcrypt |
| Containerization | Docker |
| CI/CD | Jenkins |
| Version Control | Git, GitHub |
| Container Registry | Docker Hub |
| Cloud Platform | AWS EC2 |
| Infrastructure as Code | Terraform |

## System Architecture

```text
              Developer
                  |
                  v
              GitHub
                  |
                  v
               Jenkins
                  |
           Build Docker Image
                  |
                  v
             Docker Hub
                  |
                  v
              AWS EC2
                  |
             Docker Container
                  |
                  v
          Node.js Chat Application
                  |
                  v
             Web Browser
```

### Application Architecture

```text
        User Browser
              |
              v
       HTML / CSS / JS
              |
              v
       Node.js + Express
              |
       ------------------
       |                |
       v                v
 Authentication    Socket.IO
       |                |
   JWT + bcrypt    Real-Time Chat
                        |
                        v
                Connected Users
```

## Authentication and Backend Data Flow

1. **Registration:** The user submits a username and password through the registration form.
2. **Password Hashing:** The backend hashes the password using bcrypt.
3. **Login:** The server verifies the submitted password against the stored hash.
4. **JWT Generation:** After successful authentication, the server generates a JWT token.
5. **Socket Authentication:** The client sends the token when establishing a Socket.IO connection.
6. **Token Verification:** The server verifies the token before accepting the connection.
7. **Message Broadcasting:** Messages are sent to the server through Socket.IO and broadcast to connected clients.

## Project Structure

```text
chat-devops-project/
│
├── app/
│   ├── public/
│   │   ├── index.html
│   │   ├── chat.html
│   │   ├── client.js
│   │   ├── script.js
│   │   ├── style.css
│   │   ├── login.css
│   │   └── login.js
│   │
│   ├── server.js
│   └── package.json
│
├── terraform/
│
├── Dockerfile
├── Jenkinsfile
├── package.json
└── package-lock.json
```

## Docker Implementation

The application is containerized using Docker.

The Dockerfile:

```dockerfile
FROM node:18

WORKDIR /app

COPY app/package*.json ./

RUN npm install

COPY app/ .

EXPOSE 3000

CMD ["npm", "start"]
```

### Build Docker Image

```bash
docker build -t chat-app .
```

### Run Docker Container

```bash
docker run -d -p 3000:3000 --name chat-app chat-app
```

### Verify Running Containers

```bash
docker ps
```

## Jenkins CI/CD Pipeline

Jenkins automates the application deployment workflow.

The pipeline consists of the following stages:

1. **Build Docker Image:** Builds a Docker image using the application source code.
2. **Tag Image:** Tags the image for Docker Hub.
3. **Push to Docker Hub:** Authenticates with Docker Hub and uploads the image.
4. **Deploy:** Pulls the latest image and runs the application container.

### CI/CD Workflow

```text
GitHub Repository
       |
       v
 Jenkins Pipeline
       |
       v
 Docker Image Build
       |
       v
 Image Tagging
       |
       v
 Push to Docker Hub
       |
       v
 Pull Image on EC2
       |
       v
 Deploy Container
```

## AWS Deployment

The application is hosted on an AWS EC2 instance.

Deployment steps:

1. Launch an EC2 instance.
2. Configure the required security group rules.
3. Install and configure Docker on the instance.
4. Pull the application image from Docker Hub.
5. Run the Docker container.
6. Access the application through the EC2 public IP and application port.

**Application URL:**

```text
http://<EC2-PUBLIC-IP>:3000
```

Ensure that the EC2 security group allows inbound traffic on port `3000` for testing.

## Terraform

Terraform is used for Infrastructure as Code (IaC), allowing cloud infrastructure to be defined and managed through configuration files.

Common Terraform commands:

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

To remove Terraform-managed infrastructure when appropriate:

```bash
terraform destroy
```

Review the planned changes carefully before applying or destroying infrastructure.

## Prerequisites

Install the following tools before running the project:

- Node.js and npm
- Git
- Docker
- Jenkins
- AWS account
- Terraform
- Docker Hub account

## Run Locally

**1. Clone the repository**

```bash
git clone https://github.com/Sreevardhan13/chat-devops-project.git
```

**2. Navigate to the project directory**

```bash
cd chat-devops-project
```

**3. Install dependencies**

```bash
cd app
npm install
```

**4. Start the application**

```bash
npm start
```

**5. Open the application**

```text
http://localhost:3000
```

## Docker Hub

Docker Hub repository:

https://hub.docker.com/r/sreevardhan132/chat-app

## GitHub Repository

https://github.com/Sreevardhan13/chat-devops-project

## Future Enhancements

- Integrate a persistent database such as MongoDB or MySQL.
- Implement role-based access control.
- Add private messaging and group chat functionality.
- Implement secure token expiration and refresh mechanisms.
- Configure HTTPS and stronger production security.
- Add automated testing to the Jenkins pipeline.
- Improve frontend responsiveness and user experience.
- Introduce monitoring and logging for the deployed application.

## Learning Outcomes

Through this project, I gained practical experience in:

- Developing a dynamic web application using Node.js and Express.js.
- Implementing authentication using JWT and bcrypt.
- Building real-time communication using Socket.IO.
- Containerizing applications using Docker.
- Creating CI/CD workflows using Jenkins.
- Managing source code using Git and GitHub.
- Working with Docker Hub as a container registry.
- Deploying applications on AWS EC2.
- Understanding Infrastructure as Code using Terraform.

## Author

**Sreevardhan E**

GitHub: https://github.com/Sreevardhan13

LinkedIn: https://www.linkedin.com/in/sreevardhan-e/
