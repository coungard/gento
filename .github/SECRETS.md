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

## Откат приложения и БД

Перед заменой кода workflow сохраняет на VPS архив текущих файлов приложения и SHA предыдущего успешного релиза в ~/.gento-deploy. При сбое развёртывания или проверки сайта workflow восстанавливает файлы и повторяет проверку. Запуск с откатом остаётся неуспешным. База данных, .env и storage при откате файлов сохраняются.

В production сначала выпускайте совместимые изменения схемы. Удаление полей, таблиц и другие несовместимые изменения выносите в отдельный релиз после проверки совместимости предыдущей версии приложения с новой схемой. Перед таким релизом остановите запись в БД, сделайте проверенную резервную копию и сохраните SHA совместимой версии приложения. При несовместимости после сбоя удерживайте сайт в режиме обслуживания, восстановите копию MySQL и соответствующий релиз, проверьте состояние миграций, затем снимите обслуживание и проверьте сайт. Автоматический migrate:rollback не запускается.
