# Runner: codex-mercenaries

Multica runner (daemon + Codex CLI) для workspace `mercenaries`.
Один раннер на workspace; копия конвенции `runner-codex-personal-qwen4`.

## Статус

`replicas: 0` — не запускать до заполнения секретов (см. ниже) и проверки workspace.

## Секреты (заполнить вручную перед включением)

`multica-runner.sealedsecret.yaml` содержит заглушки `PLACEHOLDER_RESEAL_WITH_KUBESEAL`.
Нужны два ключа:

- `token` — personal access token workspace `mercenaries` (Settings → tokens, `mul_...`)
- `openai-token` — API-ключ Bifrost gateway

Пересоздать и запаковать:

```bash
kubectl -n multica-runners create secret generic codex-mercenaries \
  --from-literal=token='mul_...' \
  --from-literal=openai-token='<bifrost key>' \
  --dry-run=client -o yaml | kubeseal --format yaml > multica-runner.sealedsecret.yaml
```

## Включение

1. Заменить заглушки в `multica-runner.sealedsecret.yaml` (команда выше).
2. Поднять `replicas: 1` в `runner.deployment.yaml`.
3. Проверить лог пода и появление runtime в Team → Runtimes (workspace `mercenaries`).
