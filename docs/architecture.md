# Chart architecture

## Pattern: one chart per service, plus an umbrella

Each service (`api-gateway`, `auth-svc`, etc.) has its own chart. The umbrella chart `platform` lists them as dependencies and feeds shared values via the `global:` key.

This separation matters because:

1. **Independent upgrades** — `helm upgrade platform-only api-gateway charts/api-gateway` lets us roll one service forward without touching the others.
2. **Disaster recovery** — if `platform` is broken (bad subchart pin), we can still install individual charts to restore service.
3. **Per-service testing** — `helm template charts/auth-svc` renders fast; templating the whole umbrella takes 10x longer.

## What lives in `global`

- DB and Redis connection info (host, port, secret name)
- Image registry root (we tag everything `ghcr.io/ozinkovskyi/<repo>`)
- Default `imagePullPolicy`

What does NOT live in global:
- Per-service replicas (in the subchart's values, since they don't share scale)
- Service-specific env vars (subchart concern)
- Ingress hostnames (per-service)

## How images are pulled

- Registry: `ghcr.io/ozinkovskyi/acme-<service>`
- Tag: the chart's `appVersion`, unless overridden by `imageTag`
- Auth: `imagePullSecret: ghcr-token` (created out-of-band by ops)

## Persistence

None of the application pods have PersistentVolumes. State lives in:
- Postgres (RDS, managed by `acme-terraform`)
- Redis (ElastiCache, managed by `acme-terraform`)
- S3 (artifact + audit logs)

If a chart adds a PV, that's a smell — surface it in chart review.
