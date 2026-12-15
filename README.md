# Flask Platform Helm Chart

A production-structured Helm chart for deploying a Flask service across multiple environments (`dev` and `prod`) with environment-specific overrides, JSON schema validation, health probes, and automatic rolling restarts when configuration or secrets change.

## Project Structure

- `Chart.yaml` — Chart metadata and application version.
- `values.yaml` — Base default configuration.
- `values-dev.yaml` — Development overrides (`debug` logging, lower resource requests/limits).
- `values-prod.yaml` — Production overrides (`3` replicas, `warn` logging, higher resource limits, `Always` image pull policy).
- `values.schema.json` — Enforces value types and required fields during linting/rendering.
- `templates/` — `Deployment`, `Service`, `ConfigMap`, `Secret`, `_helpers.tpl`, and `NOTES.txt`.
- `.github/workflows/helm-ci.yaml` — Automated CI checks for linting and multi-environment template rendering.

## Local Validation

```bash
helm lint . -f values-dev.yaml
helm lint . -f values-prod.yaml
helm template flask-dev . -f values-dev.yaml
helm template flask-prod . -f values-prod.yaml