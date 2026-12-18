# DevSecOps Kubernetes Pipeline

This repository contains the FlixTube Kubernetes learning simulator and a GitHub Actions pipeline that builds, scans, publishes, and deploys it.

## Pipeline

On pull requests, GitHub Actions builds the container and runs Trivy against OS and application dependencies. A HIGH or CRITICAL finding fails the pipeline. Pull requests do not publish images or deploy.

On pushes to `main` and manual workflow dispatches, the workflow:

1. Builds the container image and scans it before publishing.
2. Pushes the commit-tagged image to GitHub Container Registry (GHCR).
3. Connects to the configured Kubernetes cluster.
4. Applies the `flix` namespace, internal ClusterIP service, and CPU-based HPA (2–6 replicas).
5. Applies a hardened two-replica deployment and waits for its rollout.

The deployment uses a non-root identity, restricted Pod Security namespace labels, a read-only root filesystem, dropped Linux capabilities, resource limits, health probes, and no service-account token mount.
The cluster must have the Kubernetes Metrics Server installed for HPA scaling.

## Required setup

1. Push this project to a GitHub repository with a `main` branch.
2. In **Settings → Secrets and variables → Actions**, add a `KUBECONFIG` secret. Its value must be the base64-encoded kubeconfig for the target cluster. In PowerShell, encode the kubeconfig file with:

   ```powershell
   [Convert]::ToBase64String([IO.File]::ReadAllBytes("$HOME\.kube\config"))
   ```

   Store the output directly as the GitHub secret; do not commit or share it. The associated Kubernetes identity needs permission to manage the `flix` namespace, Deployment, Service, and HorizontalPodAutoscaler.
3. Ensure GitHub Actions is enabled and the workflow has permission to write packages. The first push publishes `ghcr.io/<owner>/<repository>`. If the package is private, configure an `imagePullSecret` in the `flix` namespace so cluster nodes can pull it.
4. Push to `main` or run **Actions → DevSecOps - Build, Scan, Deploy → Run workflow**.

The workflow uses a GitHub `production` environment for deployment. Add required reviewers or deployment branch restrictions to that environment if approvals are desired.

## Access the app

The Kubernetes Service is internal (`ClusterIP`). To view the app from a machine that has `kubectl` access:

```sh
kubectl port-forward --namespace flix service/flix-simulator 8080:80
```

Then open `http://localhost:8080`.

This pipeline deploys to an existing cluster; it does not provision cluster infrastructure. The GitHub-hosted runner must be able to reach the cluster API (use a self-hosted runner if the cluster is private). Keep the kubeconfig credential scoped to this application and rotate it if exposed.
