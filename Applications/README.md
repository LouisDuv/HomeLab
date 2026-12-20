# Applications

## Available Charts

| Chart | Version | Namespace | URL | Values |
| :--- | :--- | :--- | :--- | :--- |
| `homarr` | `8.47.0` | `kube-home` | `http://homarr.homelab.com/` | [values.yaml](helm/homarr/values.yaml) |

## Installation

Mirror the upstream Helm chart into the internal Zot OCI registry (`oci://registry.homelab.com/charts`) using [mirror-chart.sh](../Infrastructure/utils/mirror-chart.sh):

```bash
./Infrastructure/utils/mirror-chart.sh <repo_name> <chart_name> <repo_url> [chart_version]

# Example
./Infrastructure/utils/mirror-chart.sh homarr-labs homarr https://homarr-labs.github.io/charts 8.47.0
```

Retrieve the chart's default `values.yaml` from Zot:

```bash
helm show values oci://registry.homelab.com/charts/<chart_name> \
  --version <chart_version> \
  --plain-http
```

## Deployment

1. Ensure the target namespaces exist:
   ```bash
   ./Infrastructure/utils/init-namespace.sh
   ```
2. *(Homarr only)* Create the required encryption secret in `kube-home`:
   ```bash
   kubectl create secret generic db-encryption \
     -n kube-home \
     --from-literal=db-encryption-key="$(openssl rand -hex 32)"
   ```
3. Deploy all releases defined in [helmfile-app.gotmpl](helm/helmfile-app.gotmpl):
   ```bash
   helmfile -f Applications/helm/helmfile-app.gotmpl sync
   ```

## Skills

- [new-service](../.agents/skills/new-service/SKILL.md) — workflow for configuring and validating a new Helm service (`values.yaml`, resource limits, `helm lint`, `helm template`, dry-run).
