# Multica

[Multica](https://github.com/multica-ai/multica) — self-hosted team workspace for coding
agents (Antigravity, Claude Code, Codex, etc.). Deployed following the same principles
as the [paperclip](../paperclip) application.

## Components

| Component  | What it is                                                        | Exposure                                    |
|------------|-------------------------------------------------------------------|---------------------------------------------|
| backend    | Go API + WebSocket server, runs DB migrations on boot             | internal only (ClusterIP)                   |
| frontend   | Next.js web app, proxies `/api`, `/ws`, `/auth` to the backend    | IngressRoute `multica.agrrh.com` (whitelist) |
| postgres   | PostgreSQL 17 (groundhog2k helm chart, like paperclip/n8n)        | internal only                               |
| runner     | Multica daemon + Codex CLI, single runtime for agent tasks        | none (outbound only)                        |

## Secrets

All secrets are SealedSecrets with placeholder values. Before merging, create the real
Secrets locally and re-seal them (the sealed-secrets controller is already deployed in
`kubernetes/tech/applications/sealed-secrets`):

```bash
# Postgres credentials (consumed by the postgres chart and the backend)
kubectl -n multica create secret generic postgres \
  --from-literal=database=multica \
  --from-literal=user=multica \
  --from-literal=password="$(openssl rand -hex 16)" \
  --dry-run=client -o yaml | kubeseal --format yaml > postgres.sealedsecret.yaml

# Backend JWT signing secret and database connection URL
kubectl -n multica create secret generic multica-secrets \
  --from-literal=jwt-secret="$(openssl rand -hex 32)" \
  --from-literal=database-url="postgres://multica:<password>@postgres.multica.svc.cluster.local:5432/multica?sslmode=disable" \
  --dry-run=client -o yaml | kubeseal --format yaml > multica-secrets.sealedsecret.yaml
```

## First-run steps (manual, after sync)

1. Open https://multica.agrrh.com and sign in. With no SMTP/Resend configured the
   verification code is printed in the backend pod logs
   (`kubectl -n multica logs deploy/multica-backend`).
2. Create a workspace, note its slug.
3. Create a personal access token in the web UI (Settings → tokens, `mul_...`).
4. Seal it and update `multica-runner.sealedsecret.yaml`:

   ```bash
   kubectl -n multica create secret generic multica-runner \
     --from-literal=token='mul_...' \
     --dry-run=client -o yaml | kubeseal --format yaml > multica-runner.sealedsecret.yaml
   ```

5. Set `MULTICA_WORKSPACE_SLUG` in `runner.deployment.yaml` to the workspace slug.
6. The runner pod logs in on first boot (state kept on the `multica-runner-data` PVC)
   and registers itself as a runtime. Check it under Team → Runtimes.

## Chat channels (Slack / Mattermost)

Multica can connect team chat channels on top of Slack-compatible messaging APIs:

| Channel    | Compatibility                                            | Connection options                                  |
|------------|----------------------------------------------------------|------------------------------------------------------|
| Slack      | native API                                               | bot token (OAuth) or incoming webhook                |
| Mattermost | Slack-compatible API (`chat.postMessage` and friends)    | PAT / bot token or incoming webhook                  |

Notes:

- Mattermost speaks the Slack API but is not identical: it uses PAT/BOT tokens
  instead of OAuth, and interactive block formats differ slightly.
- Channel credentials (tokens, webhooks) are stored in Multica's database via the
  web UI, not in the manifests in this directory; nothing channel-related needs
  to be added to `backend`/`runner` configuration here.

## Notes

- The runner image `ghcr.io/sapk/multica-agent-codex` is a community image (Multica daemon
  + Codex CLI), pinned to a daily tag. The daemon CLI inside it should be kept on the same
  release line as the backend image (`v0.17.1` here); bump both together.
- Backend `DATABASE_MIGRATION` runs automatically at startup (entrypoint), single replica
  with `Recreate` strategy avoids concurrent migrations.
- `DO_NOT_TRACK=1` disables the anonymous deployment telemetry the backend sends by default.
