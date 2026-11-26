# AGENTS.md

Репозиторий подписанных bootstrap-манифестов клиентов Konsierge. Уточняет глобальные инструкции.

- Архитектурные решения — `docs/adr/`; контракт клиента — `docs/client-contract.md` и `testdata/`, меняются вместе с `bootstrap/contract.py`.
- Приватные ключи подписи в репозиторий не попадают ни в каком виде, включая зашифрованный. В `keys/` только публичные JWK.
- `dist/*.jws` меняется только через `bin/sign`; ручная правка подписанных файлов запрещена. `version` в манифесте строго растёт.
- CI не подписывает: он проверяет подпись публичными ключами, схему, монотонность версии и публикует байты без изменений.
- Источник правды и CI — GitHub `DigitalBoxMobile/bootstrap` (ветка `main`, GitHub Actions); GitLab не используется. Уточнение для bootstrap: отличается от [git-policy](https://gitlab.konsierge.com/digitalbox/konsierge/-/blob/master/docs/agents/git-policy.md) метарепозитория (GitLab, `bin/deliver` в `dev` и `master`), потому что ruleset `main` на GitHub пускает изменения только через PR с зелёной проверкой `ci`, а merge в `main` публикует манифесты. Коммиты — Conventional Commits, как в git-policy.
- Любой скрипт публикации и проверки должен работать с рабочей машины без CI и без `konsierge.com`.
