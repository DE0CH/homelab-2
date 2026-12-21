# homelab-2

Unified, **public** GitOps repository for Deyao's homelab cluster(s). Supersedes the scattered GitOps trees previously split across `DE0CH/jarvis4`, `DE0CH/deyao-ai`, `DE0CH/aviary`, and `DE0CH/aviary-2`.

## Design Principles

- **One public GitOps source of truth:** Flux reconciles `clusters/hetzner/` in three ordered layers:
  1. `homelab-platform` (`platform/`) — cluster infrastructure (`sealed-secrets`, CloudNativePG, `cert-manager`, `cloudflared`, observability).
  2. `homelab-sealed` (`sealed/`) — **only** `bitnami.com/v1alpha1` `SealedSecret` objects, reconciled by a fenced `sealed-secrets-applier` ServiceAccount whose RBAC allows `bitnami.com/sealedsecrets` and nothing else.
  3. `homelab-apps` (`apps/`) — decoupled services (`openbao`, `transcript-db`, etc.), depending on `homelab-platform` and `homelab-sealed`.
- **Secrets via Bitnami Sealed Secrets + OpenBao:**
  - **OpenBao (`https://vault.deyaochen.com`)** is the canonical source of truth for all secret values.
  - Only `SealedSecret` manifests (strict namespace+name scope by default, never `cluster-wide`) are committed in `sealed/`.
  - The controller's public sealing certificate is committed at `infra/sealed-secrets.pem` (safe to publish).
  - Unlike ad-hoc setups with no key recovery, the sealing keypair is backed up in OpenBao (`secret/sensitive/infra/homelab-sealed-secrets`) so a rebuilt cluster can either restore the key cleanly or rotate + re-seal deterministically from OpenBao.
  - Automatic background key renewal is disabled (`keyrenewperiod: "0"`) solely to prevent git cert drift; rotation is performed explicitly by generating a new keypair, updating `infra/sealed-secrets.pem`, re-sealing from OpenBao, and retiring the old key.
- **CI guardrails (`.github/workflows/validate.yml`):**
  - Blocks any raw `kind: Secret` anywhere in this public repo.
  - Verifies `sealed/` contains exclusively strict-scoped `SealedSecret` manifests.
  - Runs `kustomize build` + `gitleaks` on every branch and PR.

## Layout

```text
clusters/hetzner/      Root Flux GitRepository & Kustomizations (platform -> sealed -> apps)
platform/              Cluster-wide controllers (sealed-secrets, cnpg, edge, observability)
apps/                  One directory per decoupled service (openbao, transcript-db, ...)
sealed/                Strict-scoped SealedSecret manifests only (applied by fenced SA)
infra/                 Public sealing cert (sealed-secrets.pem) & cluster docs
.github/workflows/     Public-repo safety & kustomize validation CI
```
