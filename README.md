# Jenkins Docker Image Lifecycle Demo

A small Java 17 Maven application packaged as `target/app.jar`, then built,
tagged, and pushed to Docker Hub by a Jenkins Declarative Pipeline.

## Project structure

```text
jenkins-docker-demo/
├── src/main/java/HelloWorld.java
├── pom.xml
├── Dockerfile
├── Jenkinsfile
├── .gitignore
└── README.md
```

## Build locally

```bash
mvn clean package
```

The build must create `target/app.jar`.

## Build and run the container locally

```bash
docker build -t jenkins-docker-demo .
docker run --rm jenkins-docker-demo
```

Expected output:

```text
Hello from Docker and Jenkins!
```

## Jenkins setup

1. Ensure the Jenkins agent has JDK 17, Maven, Docker CLI, and access to a running Docker daemon.
2. In Jenkins, add a **Username with password** credential:
   - ID: `dockerhub-creds`
   - Username: your Docker Hub username
   - Password: a Docker Hub access token (not your account password).
3. Edit `Jenkinsfile` and replace:
   - `YOUR_GITHUB_USERNAME` with your GitHub username.
   - `YOUR_DOCKERHUB_USERNAME` with your Docker Hub username.
4. Create a Jenkins Pipeline job named `Docker-Image-Lifecycle` and configure it to use this repository's `Jenkinsfile`, or use Pipeline script from SCM with branch `main`.
5. Run the job. It checks out, builds, creates the Docker image, tags it with the build number and `latest`, then pushes both tags.

The pipeline uses Windows `bat` steps, suitable for a Windows Jenkins agent. If your Jenkins agent runs Linux, change the `bat` steps to appropriate `sh` steps.

Never commit Docker Hub passwords or access tokens to Git.
