# ffmate Helm chart

Self-host [FFmate](https://github.com/welovemedia/ffmate) on Kubernetes.

```bash
helm repo add ffmate https://charts.welovemedia.io
helm repo update
helm install ffmate ffmate/ffmate -n ffmate --create-namespace
kubectl port-forward -n ffmate svc/ffmate 3000:3000   # http://127.0.0.1:3000/ui
```

Pin a chart version with `--version 0.1.0`. Pass your settings with `-f my-values.yaml`.

To upgrade:

```bash
helm repo update
helm upgrade ffmate ffmate/ffmate -n ffmate -f my-values.yaml
```

The chart is also published as an OCI artifact. With OCI, skip `helm repo add` and use `oci://ghcr.io/welovemedia/charts/ffmate` in place of `ffmate/ffmate`.

By default it runs a single instance with SQLite on a 1Gi PVC. Every `ffmate server` flag is under `ffmate:` in [values.yaml](values.yaml).

## PostgreSQL

Bring your own database. This chart does not deploy one. The database must exist; ffmate creates its tables when it starts.

Put the connection URI in a secret under the key `uri` (URL-encode special characters in the password), then point the chart to it:

```bash
kubectl create secret generic ffmate-postgres -n ffmate \
  --from-literal=uri='postgresql://ffmate:secret@postgres:5432/ffmate?sslmode=disable'
```

```yaml
externalDatabase:
  existingSecret: ffmate-postgres
  # uriKey: uri   # if your secret uses a different key
```

The URI is read when the pod starts, so restart after changing the secret.

With Postgres you can set `replicaCount` above 1 or enable `autoscaling` (ffmate cluster mode). Autoscaling scales on CPU, so set `resources.requests.cpu`.

## Media

Mount your storage with `extraVolumes` and `extraVolumeMounts`.

## Basic auth

Basic auth is recommended. Without it, anyone who can reach ffmate can run pre/post-processing scripts. Create a secret of the standard type `kubernetes.io/basic-auth` and point the chart to it:

```bash
kubectl create secret generic ffmate-basic-auth -n ffmate --type=kubernetes.io/basic-auth \
  --from-literal=username=admin --from-literal=password='change-me'
```

```yaml
ffmate:
  basicAuth:
    existingSecret: ffmate-basic-auth
    # userKey: username       # if your secret uses different keys
    # passwordKey: password
```

`/health` stays open without credentials, so the probes and `helm test` keep working.

## Test

```bash
helm test ffmate -n ffmate
```

## Releasing

Bump `version` in [Chart.yaml](Chart.yaml) and push to `main`. The [release workflow](.github/workflows/release.yaml) lints the chart and publishes it to the Helm repo on GitHub Pages (`gh-pages` branch) and to `oci://ghcr.io/welovemedia/charts/ffmate`. It skips versions that are already published.
