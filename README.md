# Complete Backend Development, GitHub Versioning and Docker Hub Publishing Workflow

## 1. Overview

When a developer finishes modifying a backend application, the recommended workflow is:

1. Finish backend development.
2. Test the application locally.
3. Commit and push the source code to GitHub.
4. Create a Git tag to preserve the source code version.
5. Build and test the Docker image.
6. Tag the Docker image with a version number and `latest`.
7. Push the Docker images to Docker Hub.
8. Update the deployment Compose file if necessary.

### Understanding GitHub and Docker Hub

| Platform | What it stores | Purpose |
|---|---|---|
| GitHub | Source code and commit history | Development and source code version management |
| Docker Hub | Built Docker images | Application distribution and deployment |

For example:

- GitHub tag `v1.0.1` preserves the source code at a particular commit.
- Docker Hub tag `1.0.1` stores the corresponding built application image.
- Docker Hub tag `latest` points to the most recently published image using that tag.

Both platforms should use matching version numbers.

---

## 2. Step 1 – Finish Backend Development

After completing your backend coding, check that:

- All required Java classes and services are completed.
- REST API endpoints work correctly.
- Database connections work correctly.
- No important compilation errors remain.
- Application configuration is correct.
- Sensitive information, such as database passwords, is not committed to GitHub.

Navigate to your project folder.

Example using PowerShell:

```powershell
cd "C:\Users\ASUS TUF GAMING\Documents\webengineering\group-a-assignment-2-group-3\ACRDEX"
```

Check the Git status:

```bash
git status
```

This shows which files have been modified, created or deleted.

---

## 3. Step 2 – Test the Application Locally

Before publishing a new version, rebuild and start the application using the development Docker Compose file.

```bash
docker compose up -d --build
```

This command:

- Builds the Spring Boot application using the local Dockerfile.
- Creates or updates the local Docker image named `acrdex:latest`.
- Starts the application and PostgreSQL containers.

Check the container status:

```bash
docker compose ps
```

Test your API using Postman.

Example:

```text
http://localhost:8080/grant-type
```

Make sure the application and its important API endpoints work correctly.

**Important:** Do not publish the image until you are satisfied with the test results.

---

## 4. Step 3 – Commit and Push Source Code to GitHub

After testing, save your completed source code to GitHub.

First, stage the modified files:

```bash
git add .
```

Create a commit:

```bash
git commit -m "Complete ACRDEX version 1.0.1"
```

Push the commit to GitHub:

```bash
git push
```

At this stage, your updated source code is saved in the GitHub repository.

However, the version has not yet been marked with a Git tag.

---

## 5. Step 4 – Create a Git Tag for the Source Code Version

Create a Git tag to identify the exact commit representing your completed version.

For example:

```bash
git tag v1.0.1
```

Push the tag to GitHub:

```bash
git push origin v1.0.1
```

GitHub now has a tag named `v1.0.1` pointing to the completed source code commit.

### Why is this important?

Git tags allow developers to retrieve previous versions of their source code.

For example:

| GitHub tag | Source code |
|---|---|
| `v1.0.0` | Original application |
| `v1.0.1` | Updated application |
| `v1.0.2` | Further updated application |

If a developer wants to retrieve the old source code from version 1.0.0, they can use:

```bash
git fetch --tags
git checkout -b restore-v1.0.0 v1.0.0
```

This creates a new branch based on the old version.

Alternatively, developers can download the ZIP archive directly from the corresponding GitHub tag or release.

### Optional: Create a GitHub Release

Open your GitHub repository:

1. Go to **Releases**.
2. Select **Create a new release**.
3. Choose the existing tag `v1.0.1`.
4. Add a release title, such as `ACRDEX v1.0.1`.
5. Describe the changes.
6. Publish the release.

GitHub automatically provides source code archives in ZIP and TAR.GZ formats.

---

## 6. Step 5 – Tag the Local Docker Image

After testing the local Docker image, prepare it for Docker Hub.

Your development Compose file builds the image using:

```yaml
app:
  build: .
  image: acrdex:latest
```

This means Docker Compose builds the application from your local source code and assigns the local image name `acrdex:latest`.

Now create two Docker Hub tags from the same tested image.

### Tag 1: Version 1.0.1

```bash
docker tag acrdex:latest junhang101/acrdex:1.0.1
```

### Tag 2: Latest

```bash
docker tag acrdex:latest junhang101/acrdex:latest
```

Both tags point to the same built image.

Check your local images:

```bash
docker images
```

You should see entries similar to:

```text
REPOSITORY          TAG       IMAGE ID
acrdex              latest    abc123
junhang101/acrdex   1.0.1     abc123
junhang101/acrdex   latest    abc123
```

The example image ID is illustrative. Your actual image ID will be different.

---

## 7. Step 6 – Push Docker Images to Docker Hub

Log in to Docker Hub:

```bash
docker login
```

Enter your Docker Hub credentials when requested.

Push the versioned image:

```bash
docker push junhang101/acrdex:1.0.1
```

Push the latest image:

```bash
docker push junhang101/acrdex:latest
```

After successful uploads, open your Docker Hub repository:

https://hub.docker.com/r/junhang101/acrdex

You should see these tags:

| Docker Hub tag | Purpose |
|---|---|
| `1.0.0` | Original published version |
| `1.0.1` | Newly published version |
| `latest` | Most recently published image |

The old `1.0.0` tag remains available as long as you do not overwrite or delete it.

**Important:** Docker tags are references to images, not separate copies of your editable IntelliJ IDEA project.

---

## 8. Step 7 – Update the Docker Hub Deployment Compose File

Your project has two Compose files with different purposes.

### A. Development Compose File

`docker-compose.yml`

```yaml
app:
  build: .
  image: acrdex:latest
```

Purpose:

- Builds the application from local source code.
- Used by developers during development and testing.
- Does not automatically upload images to Docker Hub.

### B. Docker Hub Deployment Compose File

`docker-compose.hub.yml`

For the latest version:

```yaml
app:
  image: junhang101/acrdex:latest
```

For a specific version:

```yaml
app:
  image: junhang101/acrdex:1.0.1
```

Purpose:

- Uses an already-built Docker image from Docker Hub.
- Does not require the end user to build the Spring Boot application.
- Allows users to select a published version by changing the image tag.

The rest of the Compose configuration, including PostgreSQL, environment variables, ports and volumes, should remain correctly configured.

---

## 9. Step 8 – How End Users Deploy the Application

After publishing the Docker image, users can deploy ACRDEX without manually building the backend source code.

First, clone the project repository:

```bash
git clone https://github.com/STIWK2124A-A261/group-a-assignment-2-group-3.git
```

Navigate to the ACRDEX folder:

```bash
cd group-a-assignment-2-group-3/ACRDEX
```

Create the environment file.

For Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

For Linux, macOS or Git Bash:

```bash
cp .env.example .env
```

Edit `.env` and set a database password:

```env
DB_PASSWORD=YourChosenPassword
```

Download the required images:

```bash
docker compose -f docker-compose.hub.yml pull
```

Start the application:

```bash
docker compose -f docker-compose.hub.yml up -d
```

Check the containers:

```bash
docker compose -f docker-compose.hub.yml ps
```

Test the API:

```text
http://localhost:8080/grant-type
```

---

## 10. Step 9 – How to Retrieve an Older Version

GitHub and Docker Hub allow developers and users to retrieve previous versions independently.

### A. Developer wants to modify old source code

For example, retrieve GitHub tag `v1.0.0`:

```bash
git fetch --tags
git checkout -b restore-v1.0.0 v1.0.0
```

The developer can now modify the old source code in the new branch.

They should create a new version tag when the changes are completed and tested.

### B. User wants to run an older Docker image

For example, change the image in `docker-compose.hub.yml`:

```yaml
app:
  image: junhang101/acrdex:1.0.0
```

Download and run that version:

```bash
docker compose -f docker-compose.hub.yml pull
docker compose -f docker-compose.hub.yml up -d
```

The user does not need to rebuild the application from source code.

**Database compatibility note:** Switching application versions does not automatically restore an older database schema or data. Ensure the selected application version is compatible with the existing database.

---

## 11. Complete Workflow Summary

The following is the recommended sequence whenever you finish a new backend version.

| Step | Action | Platform |
|---|---|---|
| 1 | Finish backend coding | IntelliJ IDEA |
| 2 | Build and test locally | Docker |
| 3 | Commit and push source code | GitHub |
| 4 | Create and push Git tag | GitHub |
| 5 | Tag the tested Docker image | Local Docker |
| 6 | Push versioned image and `latest` | Docker Hub |
| 7 | Update deployment Compose file if needed | Project |
| 8 | Pull and run the selected image | End user |

### Example version history

| Release | GitHub source tag | Docker Hub image tags |
|---|---|---|
| First release | `v1.0.0` | `1.0.0`, `latest` |
| Second release | `v1.0.1` | `1.0.1`, `latest` |
| Third release | `v1.0.2` | `1.0.2`, `latest` |

Each release should be created only after the corresponding source code and Docker image have been tested.

---

## 12. Important Reminders

1. Always test the application before publishing a new version.
2. Commit your source code before creating a Git tag.
3. Use a new version number for each release instead of overwriting an older version.
4. Use the same release number for the GitHub source tag and Docker Hub version tag.
5. Push both the versioned Docker image and `latest` when publishing a new release.
6. Never commit your real `.env` file or database passwords to GitHub.
7. Keep the development Compose file separate from the Docker Hub deployment Compose file.
8. Remember that GitHub stores source code history, while Docker Hub stores built application images.
9. Be careful with database migrations and compatibility when switching application versions.
10. Keep your GitHub repository, Git tags, Docker Hub tags and documentation updated.

**Final concept:** GitHub preserves the source code version for developers, while Docker Hub distributes the corresponding built application image for users. Both work together to support development, version management and deployment.

**Note:** This documentation uses the ACRDEX project as a practical example. Developers can adapt the commands, repository names, Docker image names and project directories to their own applications.
