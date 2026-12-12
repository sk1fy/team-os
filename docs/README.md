# Документация TeamOS

## Контроль задач

- [ADR КТ-01.01](https://github.com/sk1fy/amocrm-pro/blob/main/docs/adr/0038-task-control-hybrid-integration.md) —
  каноническое решение в соседнем репозитории Core: блок в Интеграциях и отдельные права,
  редактор/импорт/публикация через company, автономный режим виджета.
  Редактор и подключение доступны в разделе «Интеграции».
  [Копия решения в ClickUp](https://app.clickup.com/t/869fhtvty).

- [Модель и API КТ-01.02](https://github.com/sk1fy/team-os-backend/blob/main/docs/integrations/task-control-contract.md).

## Распределение

- [Наблюдение и пилот](distribution/rs10-observe-pilot.md) —
  текущий режим observe, ограничения и внешняя приёмка.

Открытые внешние проверки сохранены в инструкции пилота. Синтетические
UI-тесты не подтверждают живой amoCRM.
Общие запуск и режимы API — в [README](../README.md).

## GitHub CI и проверка staging

[Основной CI](../.github/workflows/ci.yml) запускает lint, unit-тесты,
сборку и локальные браузерные проверки на push в main и pull request.
[Проверка OpenAPI](../.github/workflows/academy-contract.yml) отдельно сверяет
сгенерированные типы с backend; при изменении контракта выполните
`npm run contract:generate -- ../team-os-backend/contracts/openapi/teamos.yaml`
и `npm run contract:check`.

[Academy staging browser QA](../.github/workflows/academy-staging.yml) проверяет
уже работающий тестовый backend и запускается вручную. Публикации приложения
в нём нет. Привязка к environment удалена, ручная QA больше не создаёт Deployments.
В main предусмотрен только ручной запуск. Перед запуском проверьте,
включён ли workflow в GitHub Actions и настроен ли тестовый стенд.

В Settings → Secrets and variables → Actions репозитория задайте variables
`ACADEMY_BASE_URL`, `ACADEMY_API_URL` и secrets `ACADEMY_OWNER_EMAIL`,
`ACADEMY_OWNER_PASSWORD`.
Используйте отдельного тестового owner: сценарии создают тестовых пользователей
и курсы, затем удаляют их. После настройки включите и запустите проверку:

```sh
gh workflow enable academy-staging.yml --repo sk1fy/team-os
gh workflow run academy-staging.yml --repo sk1fy/team-os
```

Сквозной MVP Контроля задач: [порядок выкладки и пилотной проверки](https://github.com/sk1fy/amocrm-pro/blob/main/docs/runbooks/task-control-mvp.md).
Редактор доступен в Интеграции → Контроль задач. В MVP CRM IDs вводятся вручную,
для подключения нужен одноразовый код из amoCRM. Правила сохраняются в TeamOS.
