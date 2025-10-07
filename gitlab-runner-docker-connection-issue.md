

---

```
# 🐳 GitLab Runner & Docker Daemon Connection Issue — Complete Guide

## 📖 Overview
This documentation explains the **“Docker daemon not connected with GitLab Runner”** issue,  
why it happens, and how to fix it step-by-step.

---

## ⚠️ Problem Description

When running a GitLab CI/CD pipeline that includes Docker commands (like `docker build` or `docker run`),  
you might encounter this error:

```

Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?

````

This means that the **GitLab Runner cannot communicate with the Docker daemon** running on the host system.

---

## 🧠 Root Cause Analysis

| Cause | Explanation |
|-------|--------------|
| 🧩 **1. Docker socket not mounted** | The GitLab Runner container doesn’t have access to the host’s Docker socket (`/var/run/docker.sock`). |
| 🔥 **2. Docker service is not running** | The Docker daemon on the host machine is inactive or stopped. |
| ⚙️ **3. Wrong executor configuration** | The Runner is using `shell` or incorrect executor instead of `docker` or `docker-in-docker (dind)`. |
| 🔐 **4. Permission issue** | The `gitlab-runner` user doesn’t belong to the `docker` group and can’t run Docker commands. |

---

## 🧰 Step-by-Step Solution

### ✅ Step 1: Verify Docker Daemon Status

Run the following commands on the host machine:

```bash
sudo systemctl status docker
````

If it’s not running, start it:

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

---

### ✅ Step 2: Mount Docker Socket to GitLab Runner

If your GitLab Runner is running inside a Docker container, recreate it with proper volume mapping:

```bash
docker run -d --name gitlab-runner --restart always \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /srv/gitlab-runner/config:/etc/gitlab-runner \
  gitlab/gitlab-runner:latest
```

**Explanation:**

* `/var/run/docker.sock:/var/run/docker.sock` → Allows the runner container to communicate with the host’s Docker daemon.
* `/srv/gitlab-runner/config` → Stores runner configuration persistently.

---

### ✅ Step 3: Register GitLab Runner with Docker Executor

Run the following command:

```bash
sudo gitlab-runner register
```

During registration, provide:

| Prompt                    | Example Value                                                 |
| ------------------------- | ------------------------------------------------------------- |
| **GitLab URL:**           | `https://gitlab.com/`                                         |
| **Registration Token:**   | *(Get from your GitLab project → Settings → CI/CD → Runners)* |
| **Description:**          | `docker-runner`                                               |
| **Tags:**                 | `docker`                                                      |
| **Executor:**             | `docker`                                                      |
| **Default Docker Image:** | `docker:latest`                                               |
| **Volumes:**              | `/var/run/docker.sock:/var/run/docker.sock`                   |

---

### ✅ Step 4: Add Docker Permissions to Runner User

If the runner is installed as a system service, add it to the Docker group:

```bash
sudo usermod -aG docker gitlab-runner
sudo systemctl restart gitlab-runner
```

---

### ✅ Step 5: Enable Docker-in-Docker (Optional)

If your CI/CD pipeline needs to build images **inside the Runner container**,
use the `docker:dind` (Docker-in-Docker) service in your `.gitlab-ci.yml` file:

```yaml
stages:
  - build

build_docker_image:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  variables:
    DOCKER_DRIVER: overlay2
  script:
    - docker version
    - docker build -t ci-demo:latest .
```

---

## 🔍 Step 6: Verify Connection

Run inside the GitLab Runner container (or in CI logs):

```bash
docker info
```

If you see output like this:

```
Server Version: 27.0.1
Storage Driver: overlay2
...
```

✅ **Your GitLab Runner is now successfully connected to the Docker daemon.**

---

## 🧩 Common Troubleshooting

| Problem                                    | Solution                                                     |
| ------------------------------------------ | ------------------------------------------------------------ |
| `Cannot connect to the Docker daemon`      | Ensure socket is mounted and Docker is running               |
| `Permission denied while accessing socket` | Add `gitlab-runner` user to `docker` group                   |
| `Docker command not found`                 | Use `image: docker:latest` in `.gitlab-ci.yml`               |
| `Pipeline stuck in pending`                | Check Runner is registered and active under project settings |

---

## 🚀 Example Verification Pipeline

Here’s a minimal working `.gitlab-ci.yml` you can test:

```yaml
stages:
  - test

docker_connection_test:
  stage: test
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker info
    - docker run hello-world
```

If the job runs successfully and prints the **“Hello from Docker!”** message,
your setup is perfect ✅

---

## 🧱 Summary

| Step | Action                               | Result                          |
| ---- | ------------------------------------ | ------------------------------- |
| 1    | Start Docker daemon                  | Docker service running          |
| 2    | Mount Docker socket                  | Runner ↔ Docker connected       |
| 3    | Register runner with Docker executor | Proper configuration            |
| 4    | Add permissions                      | Docker commands allowed         |
| 5    | Add `dind` in `.gitlab-ci.yml`       | Full CI/CD Docker build support |

---

## 🧩 References

* [GitLab Docs – Use Docker socket binding](https://docs.gitlab.com/runner/executors/docker.html#using-docker-socket-binding)
* [GitLab Docs – Using Docker-in-Docker](https://docs.gitlab.com/ee/ci/docker/using_docker_build.html)
* [Docker Docs – Manage Docker as a non-root user](https://docs.docker.com/engine/install/linux-postinstall/)

```

---

```
