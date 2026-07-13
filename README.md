**Healthcare Microservices App — README**

Quick reference to help you understand, run, and present this Java-based microservices project.

**Overview**
- **Purpose**: A simple healthcare microservices demo showing multiple Java Spring Boot services (appointment, doctor, patient, report, user), each built with Maven and containerized with Docker. The repo includes CI/CD pipeline design for code quality, security scanning, and artifact management.
- **Highlights**: modular microservices, Maven builds, Dockerfiles per service, SonarCloud (code quality), Snyk/OWASP ZAP/Trivy (security), and JFrog Artifactory (artifact registry).

**Repository Structure**
- **Root**: project metadata and top-level README.
- **Microservices**: [healthcare-microservices](healthcare-microservices)
  - [appointment-service](healthcare-microservices/appointment-service)
  - [doctor-service](healthcare-microservices/doctor-service)
  - [patient-service](healthcare-microservices/patient-service)
  - [report-service](healthcare-microservices/report-service)
  - [user-service](healthcare-microservices/user-service)

Each service contains a `pom.xml` and a `Dockerfile` used to build jars and images.

**Tech Stack**
- **Language**: Java 17
- **Framework**: Spring Boot
- **Build**: Maven
- **Container**: Docker
- **CI/CD**: GitHub Actions (self-hosted runners recommended for custom tool installs)
- **Code Quality**: SonarCloud / SonarQube
- **Security**: Snyk (SAST), OWASP ZAP (DAST), Trivy (container scanning)
- **Artifact Registry**: JFrog Artifactory

**Prerequisites (local dev / build server)**
- Java 17 installed
- Maven (3.6+) installed
- Docker installed (for building images)
- Git

**Quick local commands**
- Build one service (from repo root):
```bash
mvn -B -ntp -f healthcare-microservices/appointment-service/pom.xml clean package
```
- Run unit tests for a service:
```bash
mvn -B -ntp -f healthcare-microservices/appointment-service/pom.xml test
```
- Build Docker image for a service (example `appointment-service`):
```bash
# from repo root
docker build -t appointment-service:local -f healthcare-microservices/appointment-service/Dockerfile healthcare-microservices/appointment-service
```
- Build and test all modules (multi-module invocation):
```bash
mvn -B -ntp test
```

**Where to add Sonar / CI properties**
- Each `pom.xml` contains a single `<properties>` block. If you add Sonar properties, merge them into the existing block instead of adding a second `<properties>` element.
- Example property to add inside the existing `<properties>`:
```xml
<sonar.organization>njitech</sonar.organization>
```

**CI/CD Pipeline (recommended stages)**
- Git checkout → SAST (Snyk) → DAST (OWASP ZAP, integration tests) → Unit & Integration tests → Build (Maven) → Code Quality (SonarCloud) → SCA / Container scan (Trivy) → Publish image → Push artifact to JFrog Artifactory → Notify / Create ticket on failure.

Tips for GitHub Actions workflows
- Use dedicated workflow files under `.github/workflows/` such as `feature.yml`, `javabuild.yml`, `sonar.yml`, `test.yml`, `imagepush.yml`.
- For SonarCloud integrate using `sonarsource/sonarcloud-github-action` and set secrets (`SONAR_TOKEN`, `SONAR_ORGANIZATION`).
- For Snyk use `snyk/actions` and configure `SNYK_TOKEN` as repository secret.
- Use `trivy` to scan built images before pushing to registry.

Self-hosted runner advantages 
- Full control over installed tools, custom caching, larger compute for builds, ability to run privileged Docker builds, and no runner-minute limits.
- Must manage security and updates yourself.

Security & Quality best practice
- Run both security scanning (Snyk/Trivy/OWASP ZAP) and code quality (SonarCloud) in the same pipeline to get complementary results: Snyk finds vulnerable libraries, Sonar finds code smells and coverage issues.

JFrog Artifactory
- Use Artifactory to host built artifacts and Docker images (or use Docker registry) and configure credentials as GitHub secrets (`JFROG_API_KEY`, `JFROG_URL`).

Presenting this project in an interview — short talking points
- **Problem solved**: Demonstrates building, testing, securing, and packaging Java microservices into container images with an automated CI/CD pipeline.
- **Architecture**: Describe the multi-module microservices layout and independence of services.
- **Pipeline value**: Explain how static analysis (Sonar), SAST (Snyk), DAST (ZAP), and container scanning (Trivy) reduce production risk.
- **Self-hosted runner tradeoffs**: performance and tool control vs maintenance overhead.
- **Observability**: mention adding logs, metrics, and health checks (future improvement).



