# Infrastructure Basic Tools & Core Services

This directory orchestrates the automated provisioning and deployment of baseline platform services for the Kubernetes cluster.

Using **Helm** and **custom/native Helm charts**, these components establish the essential foundational layers required before deploying higher-level workloads, covering ingress routing, container image hosting, and observability.

---

## Core Services

| Service | Type | Chart Version | Namespace | Role / URL | Values |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `traefik` | Custom (local) | `0.0.1` | `kube-system` | Ingress controller & reverse proxy | [values.yaml](helm/traefik/values.yaml) |
| `zot-registry` | Custom (local) | `0.0.1` | `kube-dev` | Internal OCI registry (`http://registry.homelab.com`) | [values.yaml](helm/zot-registry/values.yaml) |
| `grafana` | Native (OCI mirrored) | `14.4.0` | `kube-monitoring` | Observability & dashboards (`http://grafana.homelab.com`) | [values.yaml](helm/grafana/values.yaml) |

---

## Deployment Architecture & Standards

To ensure reproducible deployments and avoid relying on public repositories (downtime, removed versions, or paywall transitions), upstream Helm charts are mirrored to the internal OCI registry (`oci://registry.homelab.com/charts`).

- **Immutable charts in the OCI registry:** `.tgz` archives are pulled at a pinned version from upstream and pushed to the private registry using [mirror-chart.sh](../utils/mirror-chart.sh).
- **Lightweight Git repository:** For native charts, only override files (`values.yaml`) and deployment configurations are versioned in Git.
- **Deep-merge overrides:** During deployment, Helm automatically merges the keys defined in the local `values.yaml` with the mirrored chart's default values.
- **Custom charts:** Maintained locally with their own `Chart.yaml` and `templates/` directory to adapt manifests to the cluster.

---

## Deployment

### 1. Ensure namespaces exist

```bash
./Infrastructure/utils/init-namespace.sh
```

### 2. Mirror a native upstream chart to Zot (when adding or updating)

```bash
./Infrastructure/utils/mirror-chart.sh <repo_name> <chart_name> <repo_url> [chart_version]
```

### 3. Deploy all core services with Helmfile

All releases are defined in [helmfile.gotmpl](helm/helmfile.gotmpl):

```bash
helmfile -f Infrastructure/basic-tools/helm/helmfile.gotmpl sync
```

*(To deploy a single release: `helmfile -f Infrastructure/basic-tools/helm/helmfile.gotmpl -l name=<release> sync`.)*
