# Example Voting App

A simple distributed application running across multiple Docker containers.

## Getting started

Download [Docker Desktop](https://www.docker.com/products/docker-desktop) for Mac or Windows. [Docker Compose](https://docs.docker.com/compose) will be automatically installed. On Linux, make sure you have the latest version of [Compose](https://docs.docker.com/compose/install/).

This solution uses Python, Node.js, .NET, with Redis for messaging and Postgres for storage.

Run in this directory to build and run the app:

```shell
docker compose up
```

The `vote` app will be running at [http://localhost:8080](http://localhost:8080), and the `results` will be at [http://localhost:8081](http://localhost:8081).

Alternately, if you want to run it on a [Docker Swarm](https://docs.docker.com/engine/swarm/), first make sure you have a swarm. If you don't, run:

```shell
docker swarm init
```

Once you have your swarm, in this directory run:

```shell
docker stack deploy --compose-file docker-stack.yml vote
```

## Run the app in Kubernetes

The folder k8s-specifications contains the YAML specifications of the Voting App's services.

Run the following command to create the deployments and services. Note it will create these resources in your current namespace (`default` if you haven't changed it.)

```shell
kubectl create -f k8s-specifications/
```

The `vote` web app is then available on port 31000 on each host of the cluster, the `result` web app is available on port 31001.

To remove them, run:

```shell
kubectl delete -f k8s-specifications/
```

## Architecture

![Architecture diagram](architecture.excalidraw.png)

* A front-end web app in [Python](/vote) which lets you vote between two options
* A [Redis](https://hub.docker.com/_/redis/) which collects new votes
* A [.NET](/worker/) worker which consumes votes and stores them in…
* A [Postgres](https://hub.docker.com/_/postgres/) database backed by a Docker volume
* A [Node.js](/result) web app which shows the results of the voting in real time

## Notes

The voting application only accepts one vote per client browser. It does not register additional votes if a vote has already been submitted from a client.

This isn't an example of a properly architected perfectly designed distributed app... it's just a simple
example of the various types of pieces and languages you might see (queues, persistent data, etc), and how to
deal with them in Docker at a basic level.


----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------



# GitOps CI/CD Platform on Kubernetes

An end-to-end DevOps project that takes a microservices app from `git push` to a running,
monitored deployment on Kubernetes, with no manual deployment steps.

The app is Docker's open-source [example-voting-app](https://github.com/dockersamples/example-voting-app)
(Python, Node.js, .NET, Redis, Postgres). The application code is not the point of this project.
The point is the platform around it: infrastructure as code, a CI pipeline with security scanning,
GitOps delivery with Argo CD, and monitoring. Everything runs locally for **$0**.

---

## Architecture

```mermaid
flowchart LR
  Dev[Developer] -->|git push| App[GitHub: devops-demo-app]
  App --> CI[GitHub Actions<br/>lint, secret scan, build, Trivy scan]
  CI -->|push image| GHCR[(ghcr.io)]
  CI -->|commit new image tag| GitOps[GitHub: devops-demo-gitops<br/>Helm chart]
  GitOps -->|watched by| Argo[Argo CD]
  Argo -->|deploys and self-heals| K8s[Kubernetes cluster<br/>kind on Docker]
  GHCR -->|image pulled| K8s
  TF[Terraform] -->|creates| K8s
  K8s -->|metrics| Prom[Prometheus]
  Prom --> Graf[Grafana dashboards]
  Prom --> AM[Alertmanager]
```

## Repositories

| Repository | Purpose |
|---|---|
| [devops-demo-infra](https://github.com/rambiji51/devops-demo-infra) | Terraform code that creates the Kubernetes cluster |
| [devops-demo-app](https://github.com/rambiji51/devops-demo-app) | Application code and the CI pipeline (this repo) |
| [devops-demo-gitops](https://github.com/rambiji51/devops-demo-gitops) | Helm chart, Argo CD application, monitoring configuration |

Application code and deployment configuration live in separate repositories on purpose. They have
different lifecycles, and the GitOps repo becomes the single source of truth for what runs in the cluster.

## Tech stack

| Area | Tools |
|---|---|
| Infrastructure as Code | Terraform (`tehcyx/kind` provider) |
| Containers | Docker, multi-stage Dockerfiles |
| Orchestration | Kubernetes (kind, 1 control-plane and 2 worker nodes), Helm |
| CI | GitHub Actions, Hadolint, Gitleaks, Trivy |
| Registry | GitHub Container Registry (ghcr.io) |
| CD (GitOps) | Argo CD with automated sync, prune and self-heal |
| Monitoring | kube-prometheus-stack: Prometheus, Grafana, Alertmanager |

---

## How it works

1. A push to the `vote/` folder triggers the CI workflow.
2. The pipeline lints the Dockerfile (Hadolint), scans the repo for secrets (Gitleaks),
   builds the image, and scans it with Trivy. HIGH and CRITICAL findings fail the build.
3. The image is pushed to ghcr.io, tagged with the commit SHA.
4. A second job commits the new tag to `charts/vote/values.yaml` in the GitOps repo,
   using a fine-grained access token limited to that one repository.
5. Argo CD sees the new commit and deploys it to the `dev` namespace.
6. If someone changes the cluster by hand, Argo CD reverts it to match Git.

```
git push -> CI (build + scan + push) -> Git commit (image tag) -> Argo CD -> Kubernetes
```

## CI pipeline stages

| Stage | Tool | What it catches |
|---|---|---|
| Dockerfile lint | Hadolint | Bad practices in the Dockerfile |
| Secret scan | Gitleaks | Passwords and tokens committed by mistake |
| Image build | Docker | Build errors |
| Vulnerability scan | Trivy | Known CVEs in the base image and packages |
| Push | ghcr.io | Image tagged with the commit SHA |
| Update GitOps repo | Git + fine-grained token | Triggers the deployment |

---

## Project structure

```
devops-demo-infra/
  main.tf  variables.tf  outputs.tf  versions.tf     # kind cluster (3 nodes)

devops-demo-app/
  .github/workflows/ci.yml                           # the CI pipeline
  vote/  result/  worker/                            # application services
  .trivyignore                                       # one documented false positive

devops-demo-gitops/
  charts/vote/                                       # Helm chart for the whole app
    Chart.yaml  values.yaml  templates/
  argocd/vote-dev.yaml                               # Argo CD Application
  monitoring/
    kube-prometheus-values.yaml                      # laptop-sized monitoring settings
    vote-alerts.yaml                                 # custom alert rule
```

---

## Run it yourself

### Prerequisites

Docker, kubectl, Helm, Terraform and Git. On Windows, use WSL2 with Ubuntu.
About 8 GB of RAM is enough for the app and Argo CD. Monitoring needs more headroom.

### 1. Create the cluster

```bash
git clone https://github.com/rambiji51/devops-demo-infra.git
cd devops-demo-infra
terraform init
terraform apply
export KUBECONFIG=$(terraform output -raw kubeconfig_path)
kubectl get nodes          # expect 3 nodes, all Ready
```

### 2. Install Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd -w
```

### 3. Deploy the app from Git

```bash
git clone https://github.com/rambiji51/devops-demo-gitops.git
cd devops-demo-gitops
kubectl apply -f argocd/vote-dev.yaml
kubectl get applications -n argocd     # vote-dev should become Synced / Healthy
kubectl get pods -n dev
```

### 4. Open the apps

```bash
kubectl port-forward -n dev svc/vote 8080:8080       # http://localhost:8080  (vote)
kubectl port-forward -n dev svc/result 8081:8081     # http://localhost:8081  (results)
kubectl port-forward svc/argocd-server -n argocd 9090:443   # https://localhost:9090  (Argo CD)
```

Argo CD admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

### 5. Install monitoring

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace -f monitoring/kube-prometheus-values.yaml
kubectl apply -f monitoring/vote-alerts.yaml
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80    # http://localhost:3000
```

### Clean up

```bash
cd devops-demo-infra && terraform destroy
```

---

## Things I tested

### Security scanning found real issues
Trivy flagged vulnerable packages in the base image. I upgraded the affected packages, and recorded
one accepted false positive (a setuptools SBOM finding) in `.trivyignore` instead of switching the scan off.

### Self-healing
Scaled the `vote` deployment down by hand. Argo CD noticed the cluster no longer matched Git
and restored the replica count within about a minute.

### Rollback with zero downtime
I pushed a release that points at an image tag that does not exist.

- The new pod went into `ImagePullBackOff`.
- The three healthy pods kept running, so users saw no downtime.
- Argo CD reported the application as not healthy.
- `kubectl describe pod` showed the cause: the image was not found in the registry.
- `git revert` restored the previous version, and Argo CD returned the app to Synced / Healthy.

Because Git is the source of truth, a rollback is just another commit.

### Monitoring and alerting
Grafana dashboards show CPU and memory of the app pods. A custom Prometheus rule,
`PodRestartingTooOften`, fires when a container restarts more than twice in ten minutes.
I triggered it on purpose with a pod that crashes in a loop.

---

## Challenges and what I learned

| Problem | Cause | Fix |
|---|---|---|
| CI failed in 9 seconds with "unable to resolve action" | The pinned Trivy action version tag did not exist | Ran the official Trivy container directly instead of depending on an action tag |
| Pipeline could not push to the GitOps repo | CI needed write access to a second repository | Created a fine-grained token limited to one repo with Contents read/write, stored as a secret |
| Cluster pulled no image | The package on ghcr.io was private | Made the package public |
| Trivy failed the build | Real vulnerabilities in the base image | Upgraded the packages and documented the single false positive |
| Control-plane alerts firing on kind | kind does not expose etcd, scheduler and controller-manager metrics | Disabled those scrape targets in the monitoring values |
| Argo CD install failed with an annotation error | Argo CD's CRDs are very large | Used `kubectl apply --server-side` |

Key takeaways:

- Kubernetes keeps healthy pods running during a failed rollout.
- Pipelines should use the smallest permissions that work.
- With GitOps the question changes from "what did someone run?" to "what is in Git?"

## Possible improvements

- A `prod` environment with manual sync as an approval gate
- Ingress with a hostname instead of port-forwarding
- Horizontal Pod Autoscaler, tested under load
- Alert notifications to Slack or email through Alertmanager
- NetworkPolicies with a CNI that enforces them
- Pinning Argo CD and chart versions, and automated image updates for the other services

---

## Credits

The application is [dockersamples/example-voting-app](https://github.com/dockersamples/example-voting-app)
(Apache-2.0 license). All infrastructure, pipeline, Helm chart, GitOps and monitoring configuration
in this project was written by me.

