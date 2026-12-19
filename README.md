# github-actions-security

[English](README.en.md) | **Русский**

Пример GitHub Actions workflow с базовыми security-проверками для репозитория.

## Проверки

- `gitleaks` — поиск секретов
- `semgrep` — статический анализ
- `trivy fs` — поиск уязвимостей в зависимостях/файлах

## Workflow

См. [.github/workflows/security.yml](.github/workflows/security.yml).

## Зачем

Хотел простой baseline pipeline, который ловит очевидные проблемы до merge.
