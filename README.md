# Microservice

A generic, config-driven Helm chart for deploying a microservice. Containers,
init containers, scaling, ingress, secrets, and monitoring are all driven from `values.yaml`
rather than hardcoded in templates, so one chart covers most services.

## Installing

```bash
helm install <release-name> . -f my-values.yaml
```

## Resources rendered

| Resource | Enabled by |
|---|---|
| Deployment | always |
| Service | `service.enable: true` |
| Ingress | `ingress.enabled: true` |
| Gateway API HTTPRoute | `httpRoute.enabled: true` |
| ClusterSecretStore (ESO) | `clusterSecretStore.enabled: true` |
| ServiceAccount | `serviceAccount.create: true` |
| ConfigMap(s) | entries in `configMaps` |
| Secret(s) | entries in `secrets` |
| ExternalSecret(s) (ESO) | entries in `externalSecrets` |
| PodDisruptionBudget | `pdb.enabled: true` (default) |
| HorizontalPodAutoscaler | `autoscaling.enabled: true` (ignored if KEDA is enabled) |
| KEDA ScaledObject | `deploymentConf.keda.enable: true` (takes precedence over HPA) |
| ServiceMonitor | `metrics.enabled: true` + `metrics.serviceMonitor.enabled: true` |
| PodMonitor | `metrics.enabled: true` + `metrics.podMonitoring.enabled: true` |

## Key values

### Containers

`deploymentConf.appContainers` and `deploymentConf.initContainers` are arrays of container
specs (image, env, envFrom, ports, probes, resources, volumeMounts, lifecycle). See the
commented examples in `values.yaml` for the full shape.

`envFrom.secretRefs` and `envFrom.configMapRefs` each take a list of names, so a container can
pull env vars from multiple Secrets/ConfigMaps at once:

```yaml
envFrom:
  secretRefs:
    - my-secret
    - my-other-secret
  configMapRefs:
    - my-config
```

### Selector / common labels

`selectorLabels` is used as the Deployment/Service/PDB `selector.matchLabels` as well as the
pod template labels, so **it must be set** (e.g. `selectorLabels: { app: my-service }`) or the
generated selector will be empty and the resources will be rejected by the Kubernetes API.
`commonLabels` are merged in as additional (non-selector) labels on all resources.

### Scaling

Pick one:
- `deploymentConf.replicaCount` — static replica count (default when neither HPA nor KEDA is enabled).
- `autoscaling.enabled: true` — standard CPU/memory-based HPA.
- `deploymentConf.keda.enable: true` — KEDA `ScaledObject` with a custom trigger; takes
  precedence over the standard HPA if both are enabled.

`deploymentConf.shutdown: true` forces the Deployment to 0 replicas regardless of the above.

### Ingress

```yaml
ingress:
  enabled: true
  className: nginx
  hosts:
    - host: my-service.example.com
      paths:
        - path: /
          pathType: Prefix
          servicePort: 8080
  tls:
    - secretName: my-service-tls
      hosts:
        - my-service.example.com
```

### Gateway API (HTTPRoute)

Alternative to Ingress for clusters using [Gateway API](https://gateway-api.sigs.k8s.io/).
Points at an existing `Gateway` via `parentRefs` — this chart doesn't create the Gateway
itself. `backendRefs[].name` defaults to the chart's fullname if omitted, so you only need
to set it explicitly for things like a canary backend:

```yaml
httpRoute:
  enabled: true
  parentRefs:
    - name: my-gateway
      namespace: gateway-system
      sectionName: http
  hostnames:
    - my-service.example.com
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - port: 8080
```

### Secrets

```yaml
secrets:
  - name: my-service-secret
    type: Opaque
    stringData:
      API_KEY: "changeme"
```

### External Secrets (ESO)

Optional — only renders if you add entries, and only works if the
[External Secrets Operator](https://external-secrets.io) is installed on the cluster.

`clusterSecretStore.enabled: true` renders a `ClusterSecretStore` (AWS Secrets Manager or
GCP Secret Manager) that authenticates using the chart's own ServiceAccount (annotate it for
IRSA / Workload Identity via `serviceAccount.annotations`). If you already have a
SecretStore/ClusterSecretStore on the cluster, skip this and just point `externalSecrets`
at it by name.

Each `externalSecrets` entry syncs one or more remote secrets into a single Kubernetes Secret:

```yaml
clusterSecretStore:
  enabled: true
  provider: aws
  aws:
    service: SecretsManager
    region: us-east-2

externalSecrets:
  - name: webapp-secrets
    refreshInterval: "168h"
    secretStoreName: cluster-secret-store
    targetSecretName: webapp-secrets
    dataFrom:
      - remoteKey: applications/prod/db/dbsecret
      - remoteKey: applications/prod/shared/third-party-integrations
```

## Sample values

See [`sample/`](sample/) for runnable example values files:

- `values.yaml` — HTTP service with Ingress, standard HPA, PDB, ServiceMonitor.
- `values-keda.yaml` — background worker scaled by a KEDA `ScaledObject`.
- `values-eso.yaml` — secret synced via the External Secrets Operator.
- `values-gatewayapi.yaml` — HTTP service exposed via Gateway API `HTTPRoute`.

## Validating locally

```bash
helm lint .
helm template <release-name> . -f my-values.yaml

# Each sample should also lint/render cleanly on its own
helm lint . -f sample/values.yaml
helm lint . -f sample/values-keda.yaml
helm lint . -f sample/values-eso.yaml
helm lint . -f sample/values-gatewayapi.yaml
```

## Releasing

Bump `version` in `Chart.yaml` and push to `master`. [`.github/workflows/release.yml`](.github/workflows/release.yml)
then packages the chart, attaches it to a GitHub Release tagged `v<version>`, and pushes it as
an OCI artifact to `ghcr.io/<owner>/charts`:

```bash
helm install <release-name> oci://ghcr.io/<owner>/charts/microservice --version <version>
```

A version that's already tagged is skipped, so re-pushing without bumping `version` is a no-op.
