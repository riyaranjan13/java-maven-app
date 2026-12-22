# Java Maven App – Cloud & DevOps Deployment

A containerized Java/Spring Boot application demonstrating a practical DevOps deployment workflow using Maven, Docker, Jenkins, GitHub Actions, GitHub Container Registry (GHCR), and Azure Container Apps.

## 🚀 Project Overview


## 🛠️ Technologies Used

### Application

* Java 21
* Spring Boot
* Maven
* JUnit 5

### Containerization

* Docker
* Docker Image Versioning

### DevOps / CI-CD

* Git
* GitHub
* Maven Build & Testing
* SonarQube
* Jenkins

## 📁 Project Structure

```text
hello-world/
│
├── Dockerfile
├── Jenkinsfile
├── pom.xml
│
├── src/
│   ├── main/
│   │   └── java/
│   │       └── com/
│   │           └── devops/
│   │               └── App.java
│   │
│   └── test/
│       └── java/
│           └── com/
│               └── devops/
│                   └── AppTest.java
│
└── target/
```

## 💻 Application

The application exposes a simple REST endpoint:

```text
GET /hello
```

Response:

```text
Hello from Azure!
```

The Spring Boot application runs on:

```text
Port: 8080
```

## 🔨 Build the Application

Clone the repository:

```bash
git clone https://github.com/riyaranjan13/java-maven-app.git
cd java-maven-app
```

Build and test:

```bash
mvn -f hello-world/pom.xml clean verify
```

Expected result:

```text
BUILD SUCCESS
```

## 🐳 Docker

Build the Docker image from the application directory:

```bash
cd hello-world
docker build -t hello-world:v2 .
```

Run locally:

```bash
docker run -d \
  --name hello-world-v2 \
  -p 8080:8080 \
  hello-world:v2
```

Test:

```bash
curl http://localhost:8080/hello
```

Expected:

```text
Hello from Azure!
```

## 🚀 Publish the image to GHCR

The GitHub Actions workflow at `.github/workflows/publish-ghcr.yml` runs on pushes to `main`. It builds and tests the app, then publishes a commit-tagged image and `latest` to `ghcr.io/riyaranjan13/java-maven-app`. This workflow only publishes the image; Azure Container Apps pull/deployment steps can be added separately.

The workflow uses the repository-provided `GITHUB_TOKEN` with `packages: write`, so no Azure credentials or GHCR personal access token are required to publish. The package's visibility is managed in GitHub Packages settings.

To publish, push a commit to `main`. Once the workflow succeeds, the image can be found in the repository's GitHub Packages page.
