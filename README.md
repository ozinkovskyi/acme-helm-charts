# acme-helm-charts

Helm charts for deploying the Acme Workflow platform onto the EKS cluster provisioned by [acme-terraform](https://github.com/ozinkovskyi/acme-terraform). One chart per service.

## Charts

| Chart | Service | Image |
|---|---|---|
| `api-gateway` | acme-api-gateway | `ghcr.io/ozinkovskyi/acme-api-gateway` |
| `auth-svc` | acme-auth-svc | `ghcr.io/ozinkovskyi/acme-auth-svc` |
| `billing-svc` | acme-billing-svc | `ghcr.io/ozinkovskyi/acme-billing-svc` |
| `notifications-svc` | acme-notifications-svc | `ghcr.io/ozinkovskyi/acme-notifications-svc` |
| `workflows-engine` | acme-workflows-engine | `ghcr.io/ozinkovskyi/acme-workflows-engine` |
| `admin-ui` | acme-admin-ui | `ghcr.io/ozinkovskyi/acme-admin-ui` |
| `integrations-slack` | acme-integrations-slack | `ghcr.io/ozinkovskyi/acme-integrations-slack` |
| `integrations-github` | acme-integrations-github | `ghcr.io/ozinkovskyi/acme-integrations-github` |
| `integrations-jira` | acme-integrations-jira | `ghcr.io/ozinkovskyi/acme-integrations-jira` |
| `integrations-discord` | acme-integrations-discord | `ghcr.io/ozinkovskyi/acme-integrations-discord` |

## Install

```bash
helm dependency update charts/platform
helm install acme charts/platform -f values/prod.yaml -n acme --create-namespace
```

`charts/platform` is an umbrella chart with all services as subchart dependencies. Use it for full-stack installs. To install just one service, target its chart directly.

## Docs

- [Architecture](./docs/architecture.md)
- [Upgrades](./docs/upgrades.md)
- [Secrets management](./docs/secrets.md)
