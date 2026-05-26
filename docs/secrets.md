# Secrets management

## We use External Secrets Operator (ESO)

Secrets in our charts reference k8s Secret objects by name; the Secret objects themselves are populated by ESO from AWS Secrets Manager. The flow:

```
AWS Secrets Manager  ──(IRSA)──►  ESO  ──►  k8s Secret  ──envFrom──►  Pod
```

## Why ESO, not direct AWS SDK in the app

1. Apps don't need IAM permissions to read secrets — only ESO does
2. Secret rotation in AWS Secrets Manager automatically syncs to k8s Secret on the next reconcile (~1 min)
3. Audit trail is centralized in CloudTrail (single resource being read)

## What's stored where

| Secret | AWS Secret Manager key | k8s Secret name | Consumers |
|---|---|---|---|
| Postgres credentials | `acme/<env>/db` | `acme-db-credentials` | api-gateway, workflows-engine, all svc |
| Redis credentials | `acme/<env>/redis` | `acme-redis-credentials` | api-gateway, workflows-engine |
| GitHub App private key | `acme/<env>/github-app` | `acme-github-app` | integrations-github |
| Slack signing secret | `acme/<env>/slack` | `acme-slack` | integrations-slack |
| Jira API token | `acme/<env>/jira` | `acme-jira` | integrations-jira |
| Discord bot token | `acme/<env>/discord` | `acme-discord` | integrations-discord |

## Anti-patterns

- **Never put a secret value directly in values.yaml** — that gets committed.
- **Never read AWS Secrets Manager directly from app code** — defeats the audit centralization.
- **Don't use Sealed Secrets** — we evaluated and rejected because rotation requires re-encrypting + re-committing on every rotation, vs. ESO which is automatic.
