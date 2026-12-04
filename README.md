# Aviz Networks Helm Charts

[![Artifact Hub](https://img.shields.io/badge/Artifact%20Hub-aviz--operator-417598?logo=artifacthub)](https://artifacthub.io/packages/search?ts_query_web=aviz-operator)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## Usage

[Helm](https://helm.sh) must be installed to use the charts. Please refer to
Helm's [documentation](https://helm.sh/docs/) to get started.

Once Helm is set up properly, add the repo as follows:

```sh
helm repo add aviz https://aviznetworks.github.io/charts
helm repo update
```

You can then run `helm search repo aviz` to see the charts.

## Charts

| Chart | Description | Source |
|---|---|---|
| `aviz/aviz-operator` | Kubernetes operator for Aviz ONES AI fabrics: tenants, GPU allocations and VPC peerings | [AvizNetworks/aviz-operator](https://github.com/AvizNetworks/aviz-operator) |

### Install aviz-operator

The chart gets its webhook certificate from cert-manager and reads the ONES
connection settings from a Secret, so create both first:

```sh
helm install cert-manager oci://quay.io/jetstack/charts/cert-manager \
  -n cert-manager --create-namespace --set crds.enabled=true --wait
kubectl create namespace aviz-operator-system
kubectl -n aviz-operator-system create secret generic ones-credentials \
  --from-literal=ONES_HOST=https://<ones-host> \
  --from-literal=ONES_USERNAME=<user> \
  --from-literal=ONES_PASSWORD=<password>
helm install aviz-operator aviz/aviz-operator -n aviz-operator-system --wait
```

See the [aviz-operator README](https://github.com/AvizNetworks/aviz-operator#readme)
for the chart's values and other ways to install.

## How charts are published

Each chart lives in its own repository and is packaged by that repository's
release workflow, which attaches the `.tgz` to its GitHub release and adds the
version to [`index.yaml`](https://aviznetworks.github.io/charts/index.yaml) on
this repository's `gh-pages` branch. GitHub Pages serves that branch.
