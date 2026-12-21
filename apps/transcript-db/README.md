# transcript-db (Deployment)

Dedicated HA deployment of `DE0CH/transcript-db`:
- **PostgreSQL 18 + `pgvector`:** 2-instance CNPG cluster (`transcript-db-pg`, `1Gi` RAM, `15Gi` storage) with 30-day Barman WAL/base backups to `s3://de0ch-claude-6fdff6/transcript-db-pg-backups/`. Marked `kustomize.toolkit.fluxcd.io/prune: disabled`.
- **Stateless API + Web UI:** 2 replicas of `ghcr.io/de0ch/transcript-db` (`maxUnavailable: 0`, zero PVCs, fenced `256Mi` `/tmp` `emptyDir`).
- **Cloudflare Access Edge Auth:** NetworkPolicy admits ingress **only** from `cloudflared` (`services` / `jarvis2-edge` namespaces). No application-level auth or `DELETE` endpoints exist.

## Required SealedSecrets (in `sealed/`, strict scope `namespace: transcript-db`)

Seal these with `kubeseal --cert infra/sealed-secrets.pem` (values sourced from OpenBao) before adding `transcript-db` to `apps/kustomization.yaml`:

1. `transcript-db-pg-owner` (`type: kubernetes.io/basic-auth`): `username=transcripts`, `password=<generated>`
2. `transcript-db-env`: `DATABASE_URL=postgres://transcripts:<password>@transcript-db-pg-rw.transcript-db.svc.cluster.local:5432/transcripts`, `OPENROUTER_API=<from secret/open/openrouter>`
3. `transcript-db-s3`: `S3_ACCESS_KEY`, `S3_SECRET_KEY` (from `secret/sensitive/infra/hetzner` for `de0ch-claude-6fdff6`)
