# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single generic, config-driven Helm chart (`microservice`, Chart.yaml apiVersion v2) for
deploying any microservice. There is no application code here — only chart templates and
values. One chart instance is reused across services by varying `values.yaml`; templates
stay generic rather than hardcoding a single container or resource shape.

## Commands

Validate after any template or values change — `helm lint` does not catch Go-template nil
pointer panics or YAML nesting mistakes, so always also render:

```bash
# Lint the chart itself
helm lint . --strict

# Lint + render against each committed example (do this for every sample after a values.yaml
# or templates/ change — they exercise different optional resources)
helm lint . -f sample/values.yaml --strict
helm lint . -f sample/values-keda.yaml --strict
helm lint . -f sample/values-eso.yaml --strict
helm lint . -f sample/values-gatewayapi.yaml --strict

helm template <release-name> . -f sample/values.yaml

# Render a single resource
helm template <release-name> . -f sample/values.yaml --show-only templates/deployment.yaml

# NOTES.txt only renders via install/upgrade (--dry-run), not `helm template`
helm install <release-name> . -f sample/values.yaml --dry-run
```

For a new template with nontrivial nesting (e.g. anything building a list of objects via
`range`/`toYaml`), don't just eyeball the indentation — pipe the rendered output through a
real YAML parser to confirm the nesting is what you intended:

```bash
helm template test . -f <values> --show-only templates/<file>.yaml \
  | python3 -c "import sys, yaml, json; print(json.dumps(list(yaml.safe_load_all(sys.stdin))[0], indent=2))"
```

`helm lint`/`helm template` against the chart and all four `sample/*.yaml` files is the full
local verification loop — there's no other test tooling in this repo.

## Releasing

`.github/workflows/release.yml` packages the chart and publishes it (GitHub Release +
`ghcr.io/<owner>/charts` OCI push) whenever `version` in `Chart.yaml` changes on `master`; a
version whose tag (`v<version>`) already exists is skipped. Bumping `version` is therefore the
release trigger — do it as part of any PR that should ship.

## Architecture

### values.yaml is the API; templates stay generic

Nearly every template is gated by an `enabled`/`enable` flag or driven by a list, and renders
nothing by default. When adding a new optional resource, follow that pattern: an
`<feature>.enabled: false` default (or an empty list), a `{{- if ... }}` guard at the top of
the template, and a documented example block in `values.yaml` plus a row in README.md's
"Resources rendered" table.

### Containers are config, not templates

`deploymentConf.appContainers` and `deploymentConf.initContainers` in `templates/deployment.yaml`
are arrays of container specs read from values — there's no per-service template to edit, you
add containers via values instead. The `appContainers` and `initContainers` loops in
`deployment.yaml` are near-duplicates of each other (env/envFrom handling especially); a bug
fix or feature in one almost always needs the same change in the other.

**Gotcha**: any field under `.envFrom` must be guarded with `and .envFrom (...)` before dotting
into a sub-key (e.g. `.envFrom.secretRefs`) — if a container omits `envFrom` entirely, `.envFrom`
is nil and dotting into it panics the whole render. This exact bug has been hit twice (both
container loops) when a condition checked a sub-field without checking `.envFrom` itself first.

`envFrom.secretRefs` / `envFrom.configMapRefs` are *lists* of names (not a single string) —
each renders as a separate `secretRef`/`configMapRef` entry under `envFrom`.

### selectorLabels is mandatory, not optional

`selectorLabels` (used for Deployment/Service/PDB `selector.matchLabels` and pod template
labels) defaults to `{}`. If a values file doesn't set it, the rendered selector is empty and
the resource is rejected by the Kubernetes API at apply time — `helm template`/`helm lint`
won't catch this. Every sample under `sample/` sets it; any new sample must too.

### Scaling precedence

Exactly one of these drives replica count, checked in this order in `templates/deployment.yaml`:
`deploymentConf.shutdown` (force 0) > `deploymentConf.keda.enable` (KEDA `ScaledObject`,
`replicas` omitted) > `autoscaling.enabled` (standard HPA, `replicas` omitted) >
`deploymentConf.replicaCount` (static). `templates/hpa.yaml` itself is also guarded against
KEDA being enabled, so both can be set without conflict.

### External Secrets Operator (ESO) integration

`templates/clustersecretstore.yaml` (gated by `clusterSecretStore.enabled`) and
`templates/externalsecret.yaml` (driven by the `externalSecrets` list) are independent:
`externalSecrets` entries reference a secret store *by name* (`secretStoreName`, always
`kind: ClusterSecretStore`), which can be the one this chart renders or one that already
exists on the cluster. The ClusterSecretStore's AWS/GCP auth reuses the chart's own
`serviceAccount.name`/annotations (IRSA / Workload Identity) rather than defining a separate
service account for ESO.

### Ingress vs Gateway API

`templates/ingress.yaml` and `templates/httproute.yaml` are independent, both optional, and
can both be enabled at once (no mutual exclusion). `httpRoute` points at a `Gateway` that must
already exist on the cluster (via `parentRefs`) — this chart never creates a `Gateway`.
`backendRefs[].name` defaults to the chart's fullname if omitted.

### sample/ is documentation, and must keep passing

Each `sample/*.yaml` is a complete, runnable values file demonstrating one feature combination
(plain HTTP service, KEDA worker, ESO, Gateway API) — not a fragment. They're the only
executable check that features compose correctly, so update the relevant sample (and
`sample/README.md`) whenever you add or change a values field, and re-run `helm lint`/`helm
template` against all of them before considering a change done.
