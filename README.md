# django-todo
A simple todo app built with django

![todo App](https://raw.githubusercontent.com/shreys7/django-todo/develop/staticfiles/todoApp.png)
### Setup
To get this repository, run the following command inside your git enabled terminal
```bash
$ git clone https://github.com/shreys7/django-todo.git
```
You will need django to be installed in you computer to run this app. Head over to https://www.djangoproject.com/download/ for the download guide

Once you have downloaded django, go to the cloned repo directory and run the following command

```bash
$ python manage.py makemigrations
```

This will create all the migrations file (database migrations) required to run this App.

Now, to apply this migrations run the following command
```bash
$ python manage.py migrate
```

One last step and then our todo App will be live. We need to create an admin user to run this App. On the terminal, type the following command and provide username, password and email for the admin user
```bash
$ python manage.py createsuperuser
```

That was pretty simple, right? Now let's make the App live. We just need to start the server now and then we can start using our simple todo App. Start the server by following command

```bash

# End-to-End CI/CD Pipeline for a Python Django Application

An automated DevOps CI/CD pipeline built using **GitHub, Jenkins, Docker, Docker Hub, and Kubernetes manifests**. Every code change triggers Jenkins to build a Docker image, tag it dynamically with the build number, push it to Docker Hub, and automatically update the Kubernetes deployment manifest (`deploy/deploy.yaml`) in GitHub for GitOps-based deployment.

---

## Architecture & Workflow

1. **Source Control (GitHub):** Application source code, `Dockerfile`, `Jenkinsfile`, and Kubernetes manifests (`deploy/deploy.yaml`) are hosted on GitHub.
2. **Continuous Integration (Jenkins):**
   - **Checkout:** Pulls the latest source code from the `main` branch using GitHub Personal Access Token (PAT) credentials.
   - **Build Docker Image:** Builds a container image of the Django Todo app tagged with `ashishj987/cicd-e2e:${BUILD_NUMBER}`.
   - **Push Artifacts:** Authenticates securely with Docker Hub using Jenkins `withCredentials` (`--password-stdin`) and pushes the versioned image to Docker Hub.
   - **Update Kubernetes Manifest (GitOps):** Checks out the manifest repository, updates the container `image:` tag in `deploy/deploy.yaml` using `sed`, and pushes the updated manifest back to GitHub.
3. **Continuous Delivery (Kubernetes / Argo CD):** Watches the `deploy/` directory in GitHub and syncs the updated image tag to the cluster automatically.

---

## Tech Stack

- **Application:** Python 3.11, Django 3.2
- **CI/CD Server:** Jenkins (Declarative Pipeline)
- **Containerization:** Docker & Docker Hub
- **Orchestration / GitOps:** Kubernetes (`deploy.yaml`) & Argo CD
- **Cloud Infrastructure:** AWS EC2 (Ubuntu)

---

## Key Learnings & Real-World Troubleshooting

Building and debugging this pipeline end-to-end provided hands-on experience solving real production DevOps issues:

1. **Credential Management & Security in Jenkins:**
   - Replaced hardcoded credentials with Jenkins **Username with Password** secrets (`withCredentials`) for both GitHub (Personal Access Token) and Docker Hub (Read/Write Access Token).
   - Used `docker login --password-stdin` to avoid exposing secrets in process logs or shell history.
2. **Docker-in-Docker / Host Socket Permissions:**
   - Resolved Docker daemon permission errors (`permission denied while trying to connect to the Docker daemon socket`) when running Jenkins inside a container by configuring `/var/run/docker.sock` permissions.
3. **Dependency & Base Image Pinning (`Dockerfile`):**
   - Diagnosed a `ModuleNotFoundError: No module named 'distutils'` failure caused by `FROM python:3` pulling Python 3.15 (which removed `distutils`, required by `django==3.2`).
   - Fixed the build reliably by pinning the base image to `FROM python:3.11-slim`.
4. **Automated GitOps Manifest Updates:**
   - Used `sed` inside the Jenkinsfile to dynamically replace the Docker image tag in `deploy/deploy.yaml` with `${BUILD_NUMBER}` and configured local Git identity (`user.name` and `user.email`) inside the container workspace to commit and push changes back to `main`.
5. **Groovy Declarative Pipeline Debugging:**
   - Troubleshot Groovy AST syntax errors, mismatched curly braces, SCM branch specifiers (`*/main` vs `*/master`), and Jenkins `Script Path` configurations.

---

## DevOps Interview Questions & Answers (Based on This Project)

### 1. Walk me through the CI/CD pipeline you built in this project.
**Answer:**  
I built a declarative Jenkins pipeline for a containerized Python Django application. When code is pushed to GitHub, Jenkins checks out the repository, builds a Docker image tagged with the unique `${BUILD_NUMBER}`, authenticates with Docker Hub using stored credentials, and pushes the image. In the final stage, Jenkins updates the image tag inside `deploy/deploy.yaml` using `sed` and pushes the commit back to GitHub so a GitOps tool like Argo CD can automatically deploy the new version to Kubernetes.

---

### 2. Why do we tag Docker images with `${BUILD_NUMBER}` instead of `latest`?
**Answer:**  
Using `latest` is mutable and makes it difficult to know which exact build is running in production or to roll back quickly. Tagging each image with `${BUILD_NUMBER}` (or a Git commit SHA) creates immutable artifacts, ensures traceability between the Git commit, Jenkins build, and running container, and allows instant rollbacks by reverting `deploy.yaml` to a previous tag.

---

### 3. How did you handle secrets and credentials securely in Jenkins?
**Answer:**  
Never hardcode passwords or tokens in a `Jenkinsfile`. I generated scoped Personal Access Tokens (PATs) for GitHub and Docker Hub, stored them in Jenkins **Manage Jenkins > Credentials**, and injected them at runtime using the `withCredentials` block. Jenkins automatically masks those environment variables in the console logs, and I used `docker login --password-stdin` so the token never appears in command-line process lists.

---

### 4. What happens if your `Dockerfile` uses `FROM python:3` instead of a pinned version?
**Answer:**  
Unpinned tags like `python:3` automatically pull the newest major/minor Python release over time, which can introduce breaking changes. In this project, `python:3` pulled Python 3.15, which removed the `distutils` module required by `django==3.2`, breaking `python manage.py migrate`. Pinning to `FROM python:3.11-slim` guarantees reproducible builds and reduces image size.

---

### 5. Why did Jenkins need access to `/var/run/docker.sock`, and what are the security implications?
**Answer:**  
Because Jenkins itself was running inside a Docker container, mounting `/var/run/docker.sock` allows the Jenkins container to communicate with the host's Docker daemon to build and push images without running a separate Docker-in-Docker daemon. In production environments, instead of `chmod 666`, best practice is to match the host's `docker` group GID inside the container or use rootless builders like **Kaniko** or **Buildah** so containers don't require privileged access to the host Docker socket.

---

### 6. How does separating the CI stage from the Kubernetes manifest update support GitOps?
**Answer:**  
Instead of giving Jenkins direct `kubectl` credentials to the Kubernetes cluster, Jenkins only updates the declarative state (`deploy/deploy.yaml`) in Git. A GitOps controller like **Argo CD** continuously monitors the Git repository, detects the new image tag commit, and reconciles the cluster state—giving us full audit history in Git, easy rollbacks via `git revert`, and stronger cluster security.

---

### 7. What troubleshooting steps did you take when `git push` failed inside the Jenkins pipeline?
**Answer:**  
First, I ensured Jenkins had a valid GitHub Personal Access Token with `repo` permissions passed via `withCredentials`. Second, because Jenkins runs inside a fresh container workspace, Git rejected commits until I configured `git config user.name` and `git config user.email` in the pipeline step. Finally, I pushed explicitly to `HEAD:main` to avoid detached `HEAD` state issues during Jenkins SCM checkouts.

$ python manage.py runserver
```

Once the server is hosted, head over to http://127.0.0.1:8000/todos for the App.

Cheers and Happy Coding :)
