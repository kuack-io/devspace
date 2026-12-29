# DevSpace

Local Kubernetes development environment for Kuack using DevSpace v2 on top of Minikube, providing hot reload and port forwarding for `node` and `agent`.

## Key Paths

- `devspace.yaml` - DevSpace v2 configuration defining `kuack` Helm deployment, `local-chart` profile (`CHART_SOURCE=local`), Go/Vite hot-reload syncs, port forwards (`node` `8081:8080`, `agent` `8080:8080`), and `devspace run e2e`.
- `manifests/` - Additional local Kubernetes manifests.

## Cross-Repo Expectations

- Expects sibling checkouts at the same directory level: `../node`, `../agent`, optional `../helm` (when `CHART_SOURCE=local`), and `../e2e` (for `devspace run e2e`).
- Changes to `../node` build layout, Go version, `../agent` npm scripts/files, or `../helm` values may require matching updates in `devspace.yaml`.
- `../registry` and Redis are not yet configured here.

## Development and Verification

- `devspace deploy` - Deploys the chart to Minikube (`kuack` namespace).
- `devspace dev` - Starts hot-reload dev loops for `node` (`localhost:8081`) and `agent` (`localhost:8080`).
- `devspace run e2e` - Runs `../e2e` local suite against the DevSpace deployment.
- Commits follow Conventional Commits (`commitlint` and `gitleaks` via `.pre-commit-config.yaml`).

## Kuack Ecosystem

| Repo | Role | Local Hint |
| --- | --- | --- |
| [kuack](https://github.com/kuack-io/kuack) | Umbrella home repo and quickstart | `../kuack` |
| [node](https://github.com/kuack-io/node) | Virtual Kubelet provider (Go) | `../node` |
| [agent](https://github.com/kuack-io/agent) | Browser agent library and demo UI (TypeScript) | `../agent` |
| [registry](https://github.com/kuack-io/registry) | Standalone OCI-to-WASM registry gateway (Go, Redis) | `../registry` |
| [helm](https://github.com/kuack-io/helm) | Helm chart deploying `kuack-node` and `kuack-agent` | `../helm` |
| [checker](https://github.com/kuack-io/checker) | Dual-target example WASM workload (Rust) | `../checker` |
| [c2w-examples](https://github.com/kuack-io/c2w-examples) | Multi-arch `container2wasm` example images | `../c2w-examples` |
| [devspace](https://github.com/kuack-io/devspace) | Local DevSpace + Minikube dev environment (this repo) | `.` |
| [e2e](https://github.com/kuack-io/e2e) | Playwright + Cucumber BDD e2e test suite | `../e2e` |
| [docs](https://github.com/kuack-io/docs) | Docs-as-code source of truth (`public/`) | `../docs` |
| [.github](https://github.com/kuack-io/.github) | GitHub organization profile (`profile/README.md`) | `../.github` |
