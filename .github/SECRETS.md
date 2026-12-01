# GitHub Secrets для CI/CD деплоя

## Environment: `production`

Создайте GitHub Environment **production** (Settings → Environments → New Environment) и добавьте следующие secrets:

| Secret | Описание | Пример |
|--------|----------|--------|
| `VPS_HOST` | IP-адрес VPS | `81.177.48.254` |
| `VPS_USER` | SSH-пользователь на VPS | `root` или `deploy` |
| `VPS_SSH_PRIVATE_KEY` | SSH private key для деплоя | Многострочный PEM-ключ |
| `VPS_KNOWN_HOSTS` | Результат `ssh-keyscan VPS_HOST` | Многострочный output |

### Как получить `VPS_KNOWN_HOSTS`:
```bash
ssh-keyscan 81.177.48.254
```

### Как сгенерировать SSH key для деплоя:
```bash
ssh-keygen -t ed25519 -C "github-actions-gento" -f gento-deploy -N ""
```
- Публичный ключ (`gento-deploy.pub`) добавить в `~/.ssh/authorized_keys` на VPS
- Приватный ключ (`gento-deploy`) — в `VPS_SSH_PRIVATE_KEY`
- Дайте минимальные права: только `git pull` и `docker compose restart`

## GitHub branch protection для `prod`

Settings → Branches → Add rule:
- Branch name pattern: `prod`
- ✅ Require pull request reviews before merging
- ✅ Require status checks to pass
- ✅ Require branches to be up to date before merging
- ❌ Disallow force push
- ❌ Disallow deletions

## Ручной запуск деплоя

1. Settings → Environments → production → Manual workflow run
2. Или: Actions → CI/CD — prod deploy → "Run workflow" → prod
