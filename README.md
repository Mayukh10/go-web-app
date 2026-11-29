# Go Web App: CI/CD to Kubernetes with GitHub Actions, Helm and Argo CD

[![CI](https://github.com/Mayukh10/go-web-app/actions/workflows/ci.yml/badge.svg)](https://github.com/Mayukh10/go-web-app/actions/workflows/ci.yml)

A small Go website (`net/http`) taken from source code to a running Kubernetes deployment with a GitOps pipeline. Every push to `main` is built, tested, linted, containerized and pushed to Docker Hub. Argo CD then rolls the new image out to an EKS cluster automatically, so nobody runs `kubectl` or `helm` by hand.

![Website](static/images/golang-website.png)

## Architecture

```
 developer ── git push ──▶ GitHub
                             │
                 ┌───────────▼────────────┐
                 │  CI: GitHub Actions    │
                 │  build → test → lint   │
                 │  docker build & push ──┼──▶ Docker Hub (mayukh1/go-web-app:<sha>)
                 │  bump tag in Helm      │
                 │  values.yaml (commit)  │
                 └───────────┬────────────┘
                             │ values.yaml changed
                 ┌───────────▼────────────┐
                 │  CD: Argo CD (GitOps)  │
                 │  watches helm/ chart   │
                 │  auto-sync + self-heal │
                 └───────────┬────────────┘
                             ▼
              EKS cluster: Deployment (3 replicas)
                 → Service (ClusterIP) → NGINX Ingress
```

## Tech stack

| Area | Tools |
|---|---|
| Application | Go 1.22, `net/http` |
| Container | Docker multi-stage build on a distroless base image |
| CI | GitHub Actions, golangci-lint, Docker Buildx |
| Packaging | Helm 3 |
| CD | Argo CD (GitOps, automated sync with self-heal) |
| Platform | Kubernetes on Amazon EKS (built locally with eksctl / AWS CLI on the Floci AWS emulator) |
| Networking | NGINX Ingress Controller |

## Repository layout

```
.
├── main.go, main_test.go       # Go web server and tests
├── static/                     # HTML pages and images served by the app
├── Dockerfile                  # multi-stage build → distroless image
├── k8s/manifests/              # plain Kubernetes manifests (Deployment, Service, Ingress)
├── helm/go-web-app-chart/      # Helm chart used by Argo CD
└── .github/workflows/ci.yml    # CI pipeline
```

## CI pipeline

The pipeline is defined in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) and runs on every push to `main`. Pushes that only change docs or manifests don't trigger it.

1. **build**: `go build` and `go test`
2. **code-quality**: `golangci-lint` (runs in parallel with build)
3. **push**: builds the Docker image and pushes `mayukh1/go-web-app:latest` and `:<commit-sha>`. This job only runs if 1 and 2 pass.
4. **update-new-tag-on-helm**: writes the new `<commit-sha>` into `helm/go-web-app-chart/values.yaml` and commits it. Argo CD deploys from that commit.

The pipeline needs two repository secrets: `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` (a Read & Write access token).

## Run it

### Locally with Go

```bash
go run main.go
# open http://localhost:8080/home
```

### With Docker

```bash
docker build -t go-web-app .
docker run -p 8080:8080 go-web-app
# open http://localhost:8080/home
```

### On Kubernetes with Helm

```bash
helm upgrade --install go-web-app ./helm/go-web-app-chart
```

### With Argo CD (GitOps)

Create an Argo CD application with these settings:

| Field | Value |
|---|---|
| Repository | `https://github.com/Mayukh10/go-web-app` |
| Path | `helm/go-web-app-chart` |
| Destination | `https://kubernetes.default.svc`, namespace `default` |
| Sync policy | Automatic, self-heal |

After that, every successful CI run is deployed automatically.

### Accessing the app through the Ingress

The Ingress serves the host `go-web-app.local`. On a local cluster, map that host to `127.0.0.1` in your hosts file and port-forward the ingress controller:

```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
# open http://go-web-app.local:8080/home
```

On EKS, the ingress controller gets an AWS load balancer instead. Point a DNS record at it.

## Pages

| Path | Page |
|---|---|
| `/home` | Home |
| `/courses` | Courses |
| `/about` | About |
| `/contact` | Contact |

## License

See [LICENSE](LICENSE).
