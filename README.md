# devops-ci-app

Учебное Flask-приложение для практической работы № 10.
Калашников Максим, ЭФБО-10-24.

CI: Pylint → pytest → Docker build → smoke-test → GHCR.
Публикация образа выполняется только из main. В Pull Request выполняются проверки без публикации.

- Health endpoint: `/health` → `{"status":"ok"}`.
- Образ: `ghcr.io/max-kalashnikov/devops-ci-app`.
- Workflow: `.github/workflows/ci.yml`.
- Производственные зависимости: `app/requirements.txt`; инструменты проверки: `requirements-dev.txt`.
- Gunicorn запускает WSGI-объект `app` из модуля `app.app`: `app.app:app`.

Конвейер запускается на GitHub-hosted runner. Python и Docker на Windows для него не требуются.
Для воспроизводимого запуска используйте тег полного SHA коммита или digest; latest меняется после успешного push в main.
Контейнер запускается от пользователя app; при ручной проверке публикуйте порт только на 127.0.0.1.

В учебной истории воспроизводятся и исправляются три отказа: недостаточное право GHCR, нарушение health-контракта и неверная точка входа Gunicorn. Итоговая main содержит исправные варианты.
