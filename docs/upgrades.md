# Upgrades

## Routine release flow

1. New container image is pushed by the source repo's CI to `ghcr.io/ozinkovskyi/acme-<service>:<sha>`
2. The source repo opens a PR here bumping that subchart's `appVersion` to `<sha>`
3. CI runs `helm lint` + `helm template` on the changed chart
4. On merge, ArgoCD (or whatever GitOps tool — see ops repo) syncs the change to the cluster

## Skipping a release

If a service has a breaking change that needs a coordinated cutover, set `enabled: false` in the umbrella `values/<env>.yaml` for that subchart, deploy, then re-enable after the cutover work is done.

## Rollback

```bash
helm rollback acme <revision-number> -n acme
```

List revisions with `helm history acme -n acme`. Rollback applies the entire umbrella back to that revision — there's no per-subchart rollback. For a per-service rollback, install that single chart at the desired version.

## Schema changes that need migration

If the underlying service requires a database migration (rare):

1. Chart's pre-install hook runs the migration (see `templates/migration-job.yaml` if present)
2. If migration is destructive, gate it behind `--set migration.enabled=true`
3. Document the migration in the source repo's CHANGELOG.md

Currently NO chart has a pre-install hook — migrations are run out-of-band by the source repo's CI before the chart bump PR is opened. This keeps charts simple at the cost of one manual step.

## Helm test job (planned)

Each chart should ship a `templates/tests/connection.yaml` that runs `helm test` against the deployed release (curl /health, etc.). Not yet implemented — tracked in OPS-2103.
