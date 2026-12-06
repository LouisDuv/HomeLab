---
name: new-service
description: Configuration of a new service, deployed via Helm on the cluster
---

# Core workflow

0. Retrieve the repository used for the Helm Chart, and the name of the charts (e.g, repo : grafana, name: grafana)
1. Get the localisation of the directory where the `values.yaml` stands. If there is not, create a directory with the name of the charts at `Infrastructure/basic-tools/helm/`. The user must give the `values.yaml` file.
2. Check if there is a `templates/` directory at the same level.
3. Fill the `values.yaml`, with minimum of settings. If some parameters required the user's attention, ask questions.
4. Set performances settings (cpu/ram requests & limits, replicas number,...) according to the cluster caracteristics.
5. Ensure the chart can be deployed by running `helm lint <path-to-chart>`, `helm template <path-to-chart> -f <path-to-values.yaml>` and `helm install my-release ./my-chart --dry-run --debug`
6. Ask the user if he wants to deploy the chart.