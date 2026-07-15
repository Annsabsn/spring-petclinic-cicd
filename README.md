# Spring Petclinic CI/CD Pipeline using Jenkins and Docker

## Project Overview

This project implements an automated CI/CD pipeline for a Java Spring Boot Petclinic application using **GitHub, GitHub Webhooks, Jenkins, Maven, Docker, Docker Hub, SSH, and AWS EC2**.

Whenever code is pushed to the `main` branch, GitHub sends a webhook to Jenkins. Jenkins checks out the latest source code, builds the application with Maven, creates a Docker image, pushes it to Docker Hub, connects to the App Server through SSH, pulls the image, removes the old container, and starts the updated application.

The pipeline was verified by changing the application message from `Welcome` to **Welcome to Annasab DevOps CI/CD Project**.

## Architecture

![Spring Petclinic CI/CD Architecture](docs/screenshots/01-architecture.png)

```text
Developer
   |
   | git push
   v
GitHub Repository
   |
   | Push Webhook
   v
Jenkins Server - AWS EC2
   |
   | Checkout -> Maven Build -> Docker Build -> Docker Push
   v
Docker Hub
   |
   | SSH deployment and docker pull
   v
App Server - AWS EC2
   |
   | Stop old container -> Remove -> Run new container
   v
Spring Petclinic Application
```

## Technologies Used

| Technology     | Purpose                        |
|----------------|---------------------------------|
| AWS EC2        | Jenkins Server and App Server   |
| GitHub         | Source code management         |
| GitHub Webhook | Automatic Jenkins trigger       |
| Jenkins        | CI/CD automation               |
| Maven          | Java application build         |
| Docker         | Containerization                |
| Docker Hub     | Docker image registry          |
| SSH            | Remote deployment              |
| Spring Boot    | Application framework          |
| Thymeleaf      | Server-side template rendering |

## AWS EC2 Infrastructure

Two EC2 instances are used: **Jenkins-Server** for CI/CD automation and **App-Server** for the deployed Docker container.

![AWS EC2 Instances](docs/screenshots/02-aws-ec2-instances.png)

The separation keeps build automation and application hosting on different servers.

## Project Structure

```text
spring-petclinic-cicd/
├── src/
├── Dockerfile
├── pom.xml
├── docker-compose.yml
├── mvnw
├── gradlew
└── README.md
```

## Maven Build

Jenkins builds the Spring Boot application with:

```bash
mvn clean package -DskipTests
```

The generated executable JAR is stored in `target/`.

### Maven Out Of Memory Issue

The first build was terminated with `Killed`. Memory investigation showed approximately 908 MiB RAM and no swap. Linux OOM logs confirmed that Java was killed by the kernel.

Diagnostic commands:

```bash
free -h
swapon --show
sudo dmesg -T | grep -Ei "out of memory|oom|killed process" | tail -20
```

A 2 GiB swap file was added:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

After adding swap, Maven successfully generated the JAR.

## Docker Configuration

The Spring Boot JAR is packaged into a Docker image.

```dockerfile
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY target/spring-petclinic-4.0.0-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Build command:

```bash
docker build -t annasab12/spring-petclinic:1.0 .
```

Run command:

```bash
docker run -d --name spring-petclinic -p 8080:8080 annasab12/spring-petclinic:1.0
```

`-p 8080:8080` maps EC2 host port 8080 to container port 8080.

## Jenkins Docker Permission

The Jenkins user needs Docker daemon access.

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
getent group docker
```

The server group verification is shown below.

![Jenkins Docker Group](docs/screenshots/03-jenkins-docker-group.png)

## Jenkins Credentials

The pipeline uses Jenkins Credentials instead of hardcoding secrets.

```text
dockerhub-credentials  -> Docker Hub username and access token
app-server-ssh-key     -> SSH private key for the App Server
```

Tokens and private keys must never be committed to GitHub.

## Jenkins Pipeline Stages

The pipeline contains five stages:

```text
Checkout
Maven Build
Docker Build
Docker Push
Deploy to App Server
```

![Jenkins Pipeline Stages](docs/screenshots/05-jenkins-pipeline-stages.png)

Example pipeline logic:

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'annasab12/spring-petclinic'
        IMAGE_TAG = '1.0'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'YOUR_GITHUB_REPOSITORY_URL'
            }
        }

        stage('Maven Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push ${IMAGE_NAME}:${IMAGE_TAG}
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to App Server') {
            steps {
                sshagent(credentials: ['app-server-ssh-key']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no ubuntu@APP_SERVER_PRIVATE_IP '
                            docker pull annasab12/spring-petclinic:1.0
                            docker stop spring-petclinic || true
                            docker rm spring-petclinic || true
                            docker run -d --name spring-petclinic -p 8080:8080 annasab12/spring-petclinic:1.0
                        '
                    '''
                }
            }
        }
    }
}
```

Replace placeholder repository and server values with your environment values. Do not publish secrets.

## App Server Verification

After deployment:

```bash
docker ps
curl -I http://localhost:8080
```

The application returned `HTTP/1.1 200`, proving that the Spring Boot container was serving HTTP traffic.

![App Server Container Test](docs/screenshots/04-app-server-container-test.png)

## GitHub Webhook

The Jenkins job uses:

```text
GitHub hook trigger for GITScm polling
```

The GitHub webhook is configured for push events with an endpoint in this format:

```text
http://JENKINS_PUBLIC_IP:8080/github-webhook/
```

Successful `ping` and `push` deliveries are shown below.

![GitHub Webhook Delivery](docs/screenshots/07-github-webhook-delivery.png)

The automatic flow is:

```text
git push
   ↓
GitHub
   ↓
Push Webhook
   ↓
Jenkins Starts Automatically
```

## CI/CD Deployment Test

Before the code update, the application displayed the default message.

![Before CI/CD Update](docs/screenshots/06-before-cicd-update.png)

The Thymeleaf template contains:

```html
<h2 th:text="#{welcome}">Welcome</h2>
```

The English message comes from:

```text
src/main/resources/messages/messages.properties
```

The value was changed from:

```properties
welcome=Welcome
```

to:

```properties
welcome=Welcome to Annasab DevOps CI/CD Project
```

Then the change was pushed:

```bash
git add src/main/resources/messages/messages.properties
git commit -m "Update welcome message"
git push origin main
```

The GitHub webhook automatically triggered Jenkins. Jenkins rebuilt the JAR, built and pushed the Docker image, and remotely replaced the App Server container.

## Final Output

![Final CI/CD Output](docs/screenshots/08-final-output.png)

The final browser output shows:

> **Welcome to Annasab DevOps CI/CD Project**

This verifies the complete pipeline:

```text
GitHub -> Webhook -> Jenkins -> Maven -> Docker -> Docker Hub -> App Server
```

## Project Screenshots

The repository includes the following project evidence:

| Screenshot | Description |
|---|---|
| `01-architecture.png` | Complete CI/CD architecture |
| `02-aws-ec2-instances.png` | Jenkins Server and App Server EC2 instances |
| `03-jenkins-docker-group.png` | Jenkins Docker group permission verification |
| `04-app-server-container-test.png` | Running application container and HTTP test |
| `05-jenkins-pipeline-stages.png` | Successful Jenkins pipeline stages |
| `06-before-cicd-update.png` | Application output before the CI/CD code update |
| `07-github-webhook-delivery.png` | Successful GitHub webhook deliveries |
| `08-final-output.png` | Final updated application output |

## Troubleshooting Notes

| Problem | Cause | Solution |
|---|---|---|
| `Waiting for next available executor` | Jenkins Built-In Node was offline | Checked node status and brought it online |
| Jenkins reported low `/tmp` space | `/tmp` was a small tmpfs | Investigated with `df -h /tmp` and `findmnt /tmp` |
| Maven showed `Killed` | Java was terminated by Linux OOM killer | Added 2 GiB swap |
| `Dockerfile: no such file or directory` | Dockerfile was missing from checked-out Git code | Added and pushed Dockerfile |
| Docker name conflict | Old `spring-petclinic` container existed | Stop and remove old container before run |
| Jenkins Server port 8080 conflict | Jenkins already uses 8080 | Used host port 8081 for temporary local container testing |
| UI still showed `Welcome` | Thymeleaf loaded `#{welcome}` from properties | Updated `messages.properties` |
| Git push authentication failed | GitHub password authentication is unsupported | Used a GitHub Personal Access Token |
| Jenkins required manual Build Now | Webhook was not configured | Added push webhook and enabled Jenkins GitHub hook trigger |

## Key Learning Outcomes

- Built a two-server AWS EC2 CI/CD architecture.
- Configured Jenkins, Maven, Docker, GitHub, and Docker Hub.
- Diagnosed a Linux OOM failure and configured swap.
- Gave Jenkins permission to use Docker.
- Managed Docker Hub and SSH secrets with Jenkins Credentials.
- Automated remote deployment through SSH.
- Configured a GitHub webhook for automatic Jenkins builds.
- Verified containers with `docker ps` and HTTP status with `curl`.
- Troubleshot Thymeleaf message resources and Docker port mapping.

## Future Improvements

- Store the pipeline in a version-controlled `Jenkinsfile`.
- Replace fixed image tag `1.0` with `${BUILD_NUMBER}` or Git commit SHA.
- Run automated tests instead of permanently using `-DskipTests`.
- Add SonarQube quality analysis.
- Add Nexus artifact management.
- Configure HTTPS for Jenkins.
- Tighten AWS Security Group access.
- Add application health checks and automatic rollback.
- Add Amazon CloudWatch monitoring and alerts.

## Author

**Annasab**

**Project:** Spring Petclinic Jenkins Docker CI/CD Pipeline
