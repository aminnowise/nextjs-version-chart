# nextjs-version-chart

Helm chart that runs nextjs-version-app and tells it which chart version installed it.

## What it does

- creates a Deployment, a Service and a ServiceAccount;
- sets `CHART_NAME` and `CHART_VERSION` on the container from `Chart.yaml`, so `/api/version` always reports the installed chart;
- uses the chart `appVersion` as the image tag when `image.tag` is empty;
- runs the pod as uid 1000, non-root, with a read-only root filesystem, all capabilities dropped and no service account token mounted;
- mounts an `emptyDir` on `/tmp`;
- probes `/api/healthz` for liveness and readiness;
- ships a `helm test` pod that fails unless `/api/version` reports the installed chart version;
- publishes to a Helm repository on GitHub Pages when `charts/**` changes on `main`.

## Architecture

Current version: chart 0.0.1, appVersion 0.1.0.

| Value | Default | Meaning |
|-------|---------|---------|
| `replicaCount` | `1` | pod count |
| `image.repository` | `nextjs-version-app` | image name |
| `image.tag` | `""` | empty uses `appVersion` |
| `image.pullPolicy` | `IfNotPresent` | pull policy |
| `service.type` | `ClusterIP` | `NodePort` exposes it on the node |
| `service.port` | `80` | Service port, forwards to container port 3000 |
| `service.nodePort` | `""` | used only for `NodePort` |
| `resources` | 50m CPU, 96Mi request, 256Mi memory limit | container resources |
| `podAnnotations`, `nodeSelector`, `tolerations`, `affinity` | empty | scheduling and metadata |

## Prerequisites

- Helm 4 (developed with 4.3.2);
- a Kubernetes cluster with the application image available to its nodes;
- for publishing: GitHub Pages enabled on the `gh-pages` branch and workflow permission to write contents.

## Running it

1. Check the chart.

```bash
helm lint --strict charts/nextjs-version
```

- expect `0 chart(s) failed`; the missing icon is reported as INFO only.

2. Install from the published repository.

```bash
helm repo add nextjs-version https://<owner>.github.io/nextjs-version-chart
helm install nextjs-version nextjs-version/nextjs-version --version 0.0.1 --namespace dev --create-namespace
```

- `<owner>` is the GitHub account that hosts this repository.

3. Verify the release.

```bash
helm test nextjs-version --namespace dev
kubectl -n dev port-forward svc/nextjs-version 8080:80
curl http://localhost:8080/api/version
```

- `helm test` ends with `Phase: Succeeded`;
- `chart.version` in the response is `0.0.1`.

## Releasing a new version

- raise `version` in `Chart.yaml` and merge to `main`; the workflow lints, packages, creates a GitHub release and updates `index.yaml` on `gh-pages`;
- an unchanged `version` is not released again.

## Rollback

```bash
helm rollback nextjs-version --namespace dev
helm uninstall nextjs-version --namespace dev
```

## Limitations

- no ingress, autoscaling or persistent storage;
- the default image name has no registry, so the image must already exist on the nodes or `image.repository` must be set.
