# lab06 — стенд и сканер образов

![macOS](https://img.shields.io/badge/macOS-ARM64-111111?logo=apple&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-29.2.1-2496ED?logo=docker&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-0.76.2-1904DA)

Безопасный compose поднят на `127.0.0.1` и остановлен. Файл `vulnerable-app.yml` не запускался: там privileged, сеть и pid хоста, `cap_add: ALL`, seccomp и apparmor сняты, каталог `/` смонтирован на запись, рядом `docker.sock`, а sshd слушает 22 порт с паролем `password`.

На macOS CIS-бенч хоста не гоняется. Уязвимости слоёв сняты Trivy.

## Состав

```text
lab06
├── docker-compose.yml
├── vulnerable-app.yml
├── config/nginx.conf
├── app/app.py
├── db/init.sql
└── audit.sh
```

## Обвязка

В корне: `LICENSE` (MIT, 2026, Крутов Алексей), `NOTICE`, `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`.

## Проверка

```bash
docker compose config
```
