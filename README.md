# TeamOS

Русскоязычное SPA для управления компанией: оргструктура и сотрудники, база знаний, канбан-задачи, академия (курсы и уроки), графики работы, распределение сделок, уведомления.

**Стек:** React 19, TypeScript, Vite, Tailwind CSS 4, TanStack Query 5, Zustand, React Router 7, Radix UI, TipTap, dnd-kit.

## Запуск

```sh
npm install
npm run dev        # dev-сервер Vite на http://localhost:5173
```

Другие команды:

```sh
npm run build      # typecheck (tsc -b) + прод-сборка
npm run lint       # ESLint
npm test           # Vitest (юнит-тесты доменной логики и API)
npm run format     # Prettier
```

## Мок-API и переход на реальный бэкенд

Для модулей с локальными данными доступен режим без сервера. В нём `src/api/fixtures.ts` — in-memory «база», `mockRequest()` в `src/api/client.ts` симулирует задержку 300–500 мс и 5% случайных ошибок. Перезагрузка страницы сбрасывает данные.

Флаги `VITE_API_MODE_*` переключают только поддерживающие их клиенты.
Основной экран контроля активности, распределение сделок и подключённый
«Контроль задач» обращаются к HTTP API
даже при выборе локальных данных в других разделах.
`VITE_API_MODE_DISTRIBUTION` управляет старым `distributionApi`.
Экран `/distribution` использует `distributionRuntimeApi`.
Для автономной проверки
используйте браузерные тесты с перехватом запросов. Пример из `.env.example`

```sh
VITE_API_URL=http://localhost:8080/api/v1
VITE_API_MODE_AUTH=http        # auth | org | kb | tasks | academy | notifications | schedule
```

Сигнатуры функций в `src/api/index.ts` — контракт с бэкендом: HTTP-реализации в `src/api/http.ts` повторяют их один в один.

### Academy V2

Единая Академия включается флагом:

```sh
VITE_ACADEMY_V2=true
```

По умолчанию (`false`) `/academy` остаётся legacy-страницей. При `true`:

- канонические маршруты `/academy/*`, player `/learn/:enrollmentId`;
- публичный external flow `/training/:token`;
- API adapters в `src/api/academy/` (`/academy/*` относительно `/api/v1`);
- query keys: `queryKeys.academyV2`, `queryKeys.externalAcademy`.

Прототипы Академии Opus и Grok удалены; используется основной раздел `/academy`.

### Текущие интеграции Rakurs

Основной экран `/activity-control` использует TeamOS API
(`src/api/activityControl.ts`). Прямой клиент SSD доступен по
`/legacy/ssd-activity`. Для прежней интеграции и автопоиска дубликатов
используются `VITE_RAKURS_ACTIVITY_API_URL`, `VITE_RAKURS_DUPLICATES_API_URL`
и `VITE_RAKURS_ACCOUNT_API_URL`. Идентификатор amoCRM берётся
из профиля компании (`amoAccountId`) после привязки одноразового registration-токена; тестовые
значения из старых виджетов не используются.

Клиенты интеграций изолированы в `src/api/rakurs/`, чтобы при переносе backend на микросервисы
заменить транспорт без изменения страниц и моделей форм.

## Структура

- `src/api/` — мок- и HTTP-клиенты, фикстуры, фабрика query-ключей (`queryKeys.ts`)
- `src/lib/` — чистая доменная логика с юнит-тестами
- `src/components/ui/` — дизайн-система на Radix-примитивах
- `src/pages/<module>/` — страницы по модулям, роуты в `src/App.tsx`
- `src/stores/` — клиентское UI-состояние (Zustand)

Документация распределения и границы проверок — в [docs/README.md](docs/README.md).

Вход администратора из amoCRM использует отдельный маршрут `/auth/amo#code=…`.
Он удаляет fragment до обмена, принимает одноразовый код через
`POST /api/v1/auth/amocrm/entry-exchange`, устанавливает сессию и очищает данные
предыдущей компании. При ошибке пользователь возвращается в настройки виджета
за новой ссылкой. Существующие персональные ссылки сотрудников остаются без изменений.
Изолированный браузерный сценарий запускается через
`npx playwright test --config=playwright.company-entry.config.ts`.
