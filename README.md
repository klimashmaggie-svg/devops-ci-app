# devops-ci-app

Учебное Flask-приложение для практической работы № 10.

CI: Pylint → pytest → Docker build → smoke-test → GHCR. Push в `main` публикует образ с тегами полного SHA и `latest`. Для Pull Request выполняются проверки без публикации.

- Health endpoint — `/health`.
- Образ — `ghcr.io/klimashmaggie-svg/devops-ci-app`.
- Workflow — `.github/workflows/ci.yml`.

Git-теги `v*` публикуются под соответствующим Docker-тегом без префикса `v`.
Параметры для развёртывания описаны в [инструкции](docs/server-setup.md).
