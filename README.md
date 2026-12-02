# GitOps Kubernetes Platform

A GitOps-based deployment platform for Kubernetes, built with Minikube, Helm, Argo CD and GitHub Actions.

The project automates the application delivery lifecycle: GitHub Actions runs tests, validates Kubernetes manifests, builds and security-scans the Docker image, publishes it to GitHub Container Registry (GHCR), and updates the image version in Git. Argo CD is configured to monitor the repository and reconcile the Kubernetes cluster with the desired state defined in Git.

Built as a Cloud & DevOps engineering project at ESPRIT.

## Architecture

CI and CD are deliberately separated:

- **GitHub Actions** handles testing, validation, image building, security scanning and publishing.
- **Argo CD** runs inside Kubernetes and manages application deployment from the Git repository.
- **Git** remains the single source of truth for deployment configuration.

See [docs/architecture.md](docs/architecture.md) for more details.

## Technology Stack

| Area | Technologies |
|---|---|
| Cloud & Infrastructure | Minikube, Kubernetes |
| Containerization | Docker, multi-stage Docker build |
| CI/CD | GitHub Actions |
| GitOps | Argo CD |
| Kubernetes Packaging | Helm |
| Container Registry | GitHub Container Registry (GHCR) |
| Security | Trivy, non-root containers, Kubernetes security contexts |
| Validation | yamllint, Helm lint, kubeconform |
| Application | Python 3.12, Flask, Gunicorn |
| Monitoring | Prometheus, Grafana, Prometheus ServiceMonitor |
| Testing | pytest |
| Version Control | Git, GitHub |

## Repository Structure

```text
gitops-kubernetes-platform/
├── .github/
│   ├── workflows/
│   │   └── ci.yaml
│   └── dependabot.yml
├── app/
│   ├── src/
│   │   └── app.py
│   ├── tests/
│   │   └── test_app.py
│   ├── Dockerfile
│   ├── requirements.txt
│   └── requirements-dev.txt
├── argocd/
│   ├── application.yaml
│   └── project.yaml
├── helm/
│   └── sample-app/
│       ├── templates/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── values-dev.yaml
├── environments/
│   └── dev/
│       └── values.yaml
├── monitoring/
│   ├── README.md
│   └── values.yaml
├── scripts/
│   ├── setup-minikube.sh
│   ├── install-argocd.sh
│   ├── install-monitoring.sh
│   ├── deploy-local.sh
│   └── configure-repo.sh
├── docs/
│   ├── architecture.md
│   ├── installation.md
│   ├── deployment-workflow.md
│   ├── troubleshooting.md
│   └── screenshots/
├── .yamllint.yaml
├── Makefile
├── README.md
└── LICENSE
```

## Prerequisites

- Linux or Windows with WSL2 and Ubuntu
- Docker
- Minikube
- kubectl
- Helm
- Git
- Python 3.12+
- GitHub account

Installation instructions and environment configuration are available in [docs/installation.md](docs/installation.md).

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/sadok-slama/gitops-kubernetes-platform.git
cd gitops-kubernetes-platform
```

### 2. Configure the repository

```bash
chmod +x scripts/*.sh
./scripts/configure-repo.sh sadok-slama
```

Replace `sadok-slama` with your GitHub username if using your own fork.

Commit and push the updated repository configuration before deploying through Argo CD.

### 3. Run application and configuration checks

```bash
make check
```

This runs the local tests and validation checks without requiring a Kubernetes cluster or Docker image build.

### 4. Start Minikube

```bash
make cluster-up
```

By default, the setup script creates or starts a Minikube profile named `gitops`. The profile can be changed using the `MINIKUBE_PROFILE` environment variable.

### 5. Install Argo CD

```bash
make argocd-install
```

### 6. Deploy the application through GitOps

```bash
make deploy-gitops
```

This registers the Argo CD project and application. Argo CD then retrieves the application configuration from Git and manages the deployment.

### 7. Verify the deployment

```bash
kubectl get applications -n argocd
kubectl get pods -n sample-app-dev
kubectl get services -n sample-app-dev
```

After a successful synchronization, the expected Argo CD application is `sample-app-dev`.

For detailed instructions, see [docs/installation.md](docs/installation.md).

## CI/CD Pipeline

The GitHub Actions workflow is defined in `.github/workflows/ci.yaml`.

| Job | Responsibility |
|---|---|
| `test` | Executes Python unit tests using pytest |
| `validate` | Runs yamllint, Helm lint, Helm template and kubeconform |
| `build-scan` | Builds the Docker image and scans it with Trivy |
| `publish` | Publishes the image to GHCR using an immutable commit-based tag |
| `update-gitops` | Updates the image tag in the GitOps configuration repository |

### Pipeline Workflow

1. A developer pushes code to GitHub.
2. GitHub Actions executes tests and configuration validations.
3. Docker builds the application image.
4. Trivy checks the image for HIGH and CRITICAL vulnerabilities.
5. If all required checks pass on `main`, the image is published to GHCR.
6. The GitOps configuration is updated with the new image tag.
7. Argo CD detects the Git change and reconciles the Kubernetes deployment.

The workflow uses GitHub's built-in token and separates CI permissions from cluster deployment responsibilities.

## GitOps Deployment

Argo CD manages the application using:

- An AppProject defining repository and deployment boundaries.
- An Application pointing to the Helm chart.
- Automated synchronization with pruning and self-healing.
- Environment-specific Helm values stored in Git.

The development environment configuration is maintained in:

```text
environments/dev/values.yaml
```

The image tag is updated automatically by the CI pipeline after successful image publication.

## Security

Security is integrated into the build and deployment process.

### Container Security

- Multi-stage Docker build.
- Minimal Python slim base image.
- Debian security package updates.
- Non-root execution using UID 10001.
- No unnecessary build dependencies in the runtime stage.

### CI/CD Security

- Trivy vulnerability scanning.
- CI failure on fixable HIGH and CRITICAL vulnerabilities.
- Immutable image tags based on Git commit SHA.
- GitHub Actions pinned to commit SHAs.
- Dependency updates through Dependabot.

### Kubernetes Security

- Non-root container execution.
- Read-only root filesystem configuration.
- Dropped Linux capabilities.
- No privilege escalation.
- Resource requests and limits.
- Liveness and readiness probes.
- ServiceAccount token automount disabled.

## Monitoring

The platform includes a monitoring configuration based on kube-prometheus-stack.

Prometheus is configured to collect application metrics exposed through:

```text
/metrics
```

The application provides metrics such as:

- `sample_app_http_requests_total`
- `sample_app_http_request_duration_seconds`

A Kubernetes ServiceMonitor configures Prometheus scraping.

Grafana provides dashboards for monitoring application and cluster behavior.

See [monitoring/README.md](monitoring/README.md) for installation and verification instructions.

## Validation and Test Results

The following checks have been executed locally during project development:

| Validation | Result |
|---|---|
| Python unit tests | 8 passed |
| yamllint | Passed |
| Helm lint — default values | Passed |
| Helm lint — development values | Passed |
| kubeconform — default manifests | 4 valid resources |
| kubeconform — development manifests | 7 valid resources |
| kubeconform — Argo CD manifests | 2 valid resources |
| Docker image build | Successful |
| Trivy image scan | 0 HIGH and CRITICAL vulnerabilities |

The Trivy scan was executed after applying Debian security updates in the runtime image.

### CI/CD Integration

The GitHub Actions workflow reached the image publication and GitOps update stages. The repository contains an automated commit generated by GitHub Actions to update the development image tag.

### Remaining Integration Validation

The following runtime checks remain to be demonstrated:

- Successful Argo CD synchronization of `sample-app-dev`.
- Application pod health and service accessibility in Kubernetes.
- Successful Prometheus scraping of application metrics.
- Grafana dashboard verification.

These checks should be documented with actual execution results and screenshots.

## Troubleshooting

For common problems involving Docker, Kubernetes, Helm, Argo CD and monitoring, see:

[docs/troubleshooting.md](docs/troubleshooting.md)

## Cleanup

To remove the GitOps application:

```bash
kubectl delete -f argocd/application.yaml
```

To remove the monitoring stack:

```bash
helm uninstall kube-prometheus-stack -n monitoring
```

To stop and remove the Minikube cluster created for this project, use the appropriate profile-specific cleanup command documented in the installation guide.

**Warning:** Deleting a Minikube profile removes the workloads and data stored in that cluster. Make sure you select the correct profile before running cleanup commands.

## Screenshots

Screenshots of actual executions can be added to:

```text
docs/screenshots/
```

Recommended screenshots:

- GitHub Actions successful pipeline.
- Trivy security scan report.
- Argo CD application showing Synced and Healthy.
- Kubernetes pods and services.
- Grafana monitoring dashboards.

Only include screenshots captured from real project executions.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE).
