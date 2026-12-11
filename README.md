# DevOps Project 1: CI/CD Pipeline with GitHub Actions and Docker Hub

![Build and Push](https://github.com/Naveen-Deekshith/devops-project/actions/workflows/ci-cd.yml/badge.svg)

A small project that shows a complete CI/CD flow. When I push code to GitHub, a GitHub Actions workflow builds a Docker image and pushes it to Docker Hub automatically. Anyone can then pull and run the image.

## Pipeline flow

```
Edit index.html -> git push -> GitHub Actions builds Docker image -> Docker Hub -> docker pull and run
```

| Stage | Where it runs | Done by |
|---|---|---|
| Push code | Local Ubuntu (WSL) terminal | Me |
| Build image | GitHub Actions runner (`ubuntu-latest`) | Automatic |
| Push image to Docker Hub | GitHub Actions runner | Automatic |
| Pull and run image | Local Ubuntu (WSL) terminal | Me |

## Tools used

- **Git and GitHub**: version control and code hosting
- **GitHub Actions**: CI/CD automation
- **Docker**: packaging the app into an image
- **Docker Hub**: storing the image
- **nginx**: web server inside the container
- **Ubuntu on WSL2**: development environment on Windows

## Project files

| File | Purpose |
|---|---|
| `index.html` | The web page |
| `Dockerfile` | Packages the page into a Docker image |
| `.github/workflows/ci-cd.yml` | The GitHub Actions workflow (the "robot") |

## Prerequisites

- GitHub account with a Personal Access Token (scopes: `repo`, `workflow`)
- Docker Hub account with an access token (Read and Write)
- Git and Docker Desktop installed, with WSL2 integration enabled

## Step-by-step setup

### Step 1: Create the repository

On GitHub click **+** then **New repository**. Name it `devops-project`, choose **Public**, tick **Add a README file**, and create it.

### Step 2: Clone it to the laptop

```bash
cd ~
git clone https://github.com/Naveen-Deekshith/devops-project.git
cd devops-project
ls
```

`git clone` downloads the repository. `ls` should show `README.md`.

### Step 3: Create the web page

```bash
echo "<h1>Hello from my DevOps project - version 1</h1>" > index.html
cat index.html
```

### Step 4: Create the Dockerfile

```bash
cd ~/devops-project
pwd
cat > Dockerfile << 'EOT'
FROM nginx
COPY index.html /usr/share/nginx/html/index.html
EOT
cat Dockerfile
```

| Line | Meaning |
|---|---|
| `FROM nginx` | Start from the official nginx web server image |
| `COPY index.html ...` | Copy my page to the folder nginx serves |

### Step 5: Build the image locally

```bash
docker build -t devops-project:local .
docker images
```

The `.` at the end means "use the Dockerfile in this folder".

### Step 6: Run and test locally

```bash
docker run -d -p 8080:80 --name proj devops-project:local
curl localhost:8080
docker rm -f proj
```

Expected output: `<h1>Hello from my DevOps project - version 1</h1>`

`-p 8080:80` connects port 8080 on my laptop to port 80 inside the container.

### Step 7: Create a Docker Hub token

Docker Hub, then profile picture, **Account settings**, **Personal access tokens**, **Generate new token**. Name it `github-actions`, access **Read and Write**, and copy it (shown only once).

### Step 8: Save secrets in GitHub

Repository **Settings**, **Secrets and variables**, **Actions**, **New repository secret**:

| Secret name | Value |
|---|---|
| `DOCKERHUB_USERNAME` | My Docker Hub username |
| `DOCKERHUB_TOKEN` | The Docker Hub token |

Secrets keep credentials out of the code. GitHub hides their values in logs.

### Step 9: Allow the workflow scope on the GitHub token

GitHub, **Settings**, **Developer settings**, **Personal access tokens**, **Tokens (classic)**. Tick `repo` and `workflow`. Without `workflow`, GitHub rejects pushes that contain workflow files.

### Step 10: Create the workflow file

```bash
mkdir -p .github/workflows
cat > .github/workflows/ci-cd.yml << 'EOT'
name: Build and Push

on:
  push:
    branches: [main]

jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ secrets.DOCKERHUB_USERNAME }}/devops-project:latest
EOT
```

| Part | Meaning |
|---|---|
| `on: push` | Run whenever code is pushed to `main` |
| `runs-on: ubuntu-latest` | GitHub provides a fresh Linux machine |
| `actions/checkout` | Downloads the repository onto the runner |
| `docker/login-action` | Logs in to Docker Hub using the secrets |
| `docker/build-push-action` | Builds the image and uploads it to Docker Hub |

YAML needs spaces for indentation, never tabs.

### Step 11: Push to GitHub

```bash
git add .
git commit -m "Add web page, Dockerfile and GitHub Actions workflow"
git push
```

### Step 12: Watch the pipeline

Open the repository **Actions** tab. The **Build and Push** run turns green when it succeeds (about 15 seconds).

### Step 13: Check Docker Hub

Docker Hub, **Repositories**. `devops-project` with the tag `latest` should be listed.

### Step 14: Pull and run the image built by the pipeline

```bash
docker rmi devops-project:local
docker run -d -p 8080:80 --name proj <DOCKERHUB-USERNAME>/devops-project:latest
curl localhost:8080
```

I deleted the local image first, so Docker must download the image from Docker Hub. That proves the pipeline built and published a working image.

### Step 15: Prove it is automatic

Change the page, then push:

```bash
echo "<h1>Hello from my DevOps project - version 2</h1>" > index.html
git add .
git commit -m "Update page to version 2"
git push
```

A new workflow run starts by itself. When it is green, update the running container:

```bash
docker pull <DOCKERHUB-USERNAME>/devops-project:latest
docker rm -f proj
docker run -d -p 8080:80 --name proj <DOCKERHUB-USERNAME>/devops-project:latest
curl localhost:8080
```

Output: `<h1>Hello from my DevOps project - version 2</h1>`

## Screenshots

### GitHub Actions run
![GitHub Actions run](docs/images/actions.png)

### Website running from the Docker Hub image
![Website running](docs/images/website.png)

## What I learned

- Writing a Dockerfile and building and running images and containers
- Port mapping between laptop and container
- Using Docker Hub tokens and GitHub secrets safely
- Writing a GitHub Actions workflow in YAML
- How a push triggers an automated build and delivery
- Difference between delivery (image on Docker Hub) and deployment (running it on a server)

## Troubleshooting

| Problem | Fix |
|---|---|
| Push rejected: workflow scope | Add the `workflow` scope to the GitHub token |
| Login step fails: unauthorized | Check secret names and that the Docker Hub token is Read and Write |
| No run in the Actions tab | File must be `.github/workflows/ci-cd.yml` and pushed to `main` |
| "invalid reference format" | Image names must be lowercase |
| Old page still shows | Run `docker pull`, then remove and recreate the container |

## Next improvements

- Add automatic tests before the build, so a broken change never reaches Docker Hub
- Tag images with the commit ID (`${{ github.sha }}`)
- Deploy the image to a cloud server (AWS EC2)
- Add Docker Compose, Kubernetes and monitoring in later projects

## Author

Naveen Annavarapu, [GitHub: Naveen-Deekshith](https://github.com/Naveen-Deekshith)
