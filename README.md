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

## 🚀 Publish to GHCR and deploy to Azure Container Apps

The GitHub Actions workflow at `.github/workflows/publish-ghcr.yml` runs on pushes to `main`. It builds and tests the app, publishes a commit-tagged image and `latest` to `ghcr.io/riyaranjan13/java-maven-app`, then configures the existing Azure Container App `myapp` to pull the private GHCR image and updates it to the commit-tagged image. Configure the app's ingress to target port `8080`.

### One-time GitHub and Azure setup

1. Configure an Azure app registration/service principal with a federated credential for this repository's `main` branch:
   - Issuer: `https://token.actions.githubusercontent.com`
   - Subject: `repo:riyaranjan13/java-maven-app:ref:refs/heads/main`
   - Audience: `api://AzureADTokenExchange`

   Grant it the **Container Apps Contributor** role on the resource group containing `myapp`.
2. Add these **Actions variables** to the GitHub repository:

   | Variable | Value |
   | --- | --- |
   | `AZURE_CLIENT_ID` | Azure app registration's client ID |
   | `AZURE_TENANT_ID` | Azure tenant ID |
   | `AZURE_SUBSCRIPTION_ID` | Azure subscription ID |
   | `AZURE_RESOURCE_GROUP` | Resource group containing `myapp` |

3. Create a GitHub classic personal access token with `read:packages` access to the private package. Add these **Actions secrets**:

   | Secret | Value |
   | --- | --- |
   | `GHCR_USERNAME` | GitHub username that can read the package |
   | `GHCR_PAT` | The token created above |

The workflow uses the repository's `GITHUB_TOKEN` with `packages: write` to publish the image. Azure uses `GHCR_USERNAME` and `GHCR_PAT` to pull it. Push to `main` to publish and deploy; the image tag deployed is the commit SHA, so each deployment uses the exact image built by that workflow run.
