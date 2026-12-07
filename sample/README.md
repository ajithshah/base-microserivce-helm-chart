# Sample values

Example values files for the chart in `..`. Each is runnable on its own:

- `values.yaml` — HTTP service: Service + Ingress, ConfigMap + Secret wired in via
  multiple `envFrom` refs, standard HPA, PDB, ServiceMonitor.
- `values-keda.yaml` — background worker scaled by a KEDA `ScaledObject` (Pulsar
  backlog trigger) instead of the standard HPA.
- `values-eso.yaml` — secret synced from an external store via the External Secrets
  Operator (`ExternalSecret` -> Kubernetes Secret -> `envFrom`).
- `values-gatewayapi.yaml` — HTTP service exposed via Gateway API `HTTPRoute` instead
  of Ingress.

```bash
# from this directory
helm lint .. -f values.yaml
helm template my-release .. -f values.yaml

helm lint .. -f values-keda.yaml
helm template my-worker .. -f values-keda.yaml

helm lint .. -f values-eso.yaml
helm template my-service .. -f values-eso.yaml

helm lint .. -f values-gatewayapi.yaml
helm template my-service .. -f values-gatewayapi.yaml
```
