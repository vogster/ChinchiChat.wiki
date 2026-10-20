# API

Всё, что умеет веб-клиент, доступно через публичный API: REST для запросов и WebSocket-шлюз для событий в реальном времени. Им пользуются [боты](Боты-и-вебхуки) и будущие клиенты для компьютера и телефона.

Для TypeScript есть готовый клиент — пакет `packages/sdk` в репозитории (`createApiClient`). Схемы всех запросов, ответов и событий описаны на zod в `packages/shared`: это самый точный справочник.

> Chinchi в бета-тесте: API может меняться между версиями. Смотрите заметки к релизам.

## REST

Базовый адрес — `https://chat.example.com/api/v1`. Тела запросов и ответов — JSON.

**Ответы:**

```json
{ "success": true, "data": { "message": { … } } }
```

```json
{ "success": false, "code": "MISSING_PERMISSIONS", "error": "Missing permissions" }
```

`code` — стабильный машиночитаемый код ошибки (`UNKNOWN_CHANNEL`, `RATE_LIMITED`, `SLOWMODE`, …), по нему стоит ветвиться. `error` — пояснение для разработчика. При ошибке проверки полей добавляется `details` со списком полей. Ошибки 5xx подробностей не раскрывают.

**Идентификаторы** — 64-битные Snowflake, в JSON **всегда строкой** (`"104521871625551872"`). Они растут со временем, поэтому история сообщений листается курсором: `?before=<id>` / `?after=<id>`.

### Авторизация

- **Браузер:** cookie сессии `chinchi_session`. Изменяющие запросы с cookie проходят проверку заголовка `Origin` (защита от CSRF).
- **Боты и нативные клиенты:** заголовок `Authorization: Bearer <токен>`. Проверки `Origin` нет.
- **Получить токен сессии:** `POST /auth/login` с телом `{ "login": "…", "password": "…" }` и заголовком `X-Auth-Mode: bearer`. В ответе будет `token`. Если у учётной записи включена 2FA, ответ вместо этого содержит `mfaTicket`, и второй шаг — `POST /auth/login/mfa` с кодом.
- **Смена email:** `POST /users/@me/email` с `{ "email": "…", "password": "…", "code": "…" }` (код — только с 2FA) отправляет ссылку на новый адрес; `POST /auth/email/confirm` с токеном из неё переносит учётную запись.
- **Вход по QR:** `POST /auth/qr` (с `X-Auth-Mode: bearer` для токена) отдаёт `ticket` с `id`, `secret`, коротким `code` и `url` для QR; вошедший пользователь подтверждает `POST /auth/qr/{id}/approve`, а клиент опрашивает `POST /auth/qr/{id}/claim` с `{ "secret": "…" }`, пока не получит `state: "approved"` и сессию. Заявка живёт 2 минуты.
- Токен бота выдаётся при создании бота и бессрочен, пока его не перевыпустят.

### Основные группы

| Группа              | Примеры                                                                              |
| ------------------- | ------------------------------------------------------------------------------------ |
| Учётная запись      | `GET /users/@me`, `PATCH /users/@me`, `PUT /users/@me/avatar`, `GET /users/@me/export` |
| Серверы             | `GET /users/@me/guilds`, `POST /guilds`, `GET /guilds/{id}`, `PATCH /guilds/{id}`    |
| Каналы              | `POST /guilds/{id}/channels`, `PATCH /channels/{id}`, `PUT /channels/{id}/permissions/{target}` |
| Сообщения           | `GET /channels/{id}/messages`, `POST /channels/{id}/messages`, `PATCH`/`DELETE /channels/{id}/messages/{mid}` |
| Реакции и закрепы   | `PUT /channels/{id}/messages/{mid}/reactions/{emoji}/@me`, `PUT /channels/{id}/pins/{mid}` |
| Файлы               | `POST /channels/{id}/attachments` → загрузка по presigned URL → `attachmentIds` в сообщении |
| Опросы              | `poll` в `POST …/messages`, `PUT /channels/{id}/polls/{mid}/answers/@me`               |
| Поиск               | `GET /guilds/{id}/messages/search?q=…`, `GET /channels/{id}/messages/search`           |
| Роли и участники    | `POST /guilds/{id}/roles`, `PUT /guilds/{id}/members/{uid}/roles/{rid}`               |
| Модерация           | `POST /guilds/{id}/members/{uid}/kick`, `PUT /guilds/{id}/bans/{uid}`, `PATCH …/timeout` |
| Приглашения         | `POST /channels/{id}/invites`, `GET`/`POST /invites/{code}`                           |
| Личные сообщения    | `GET`/`POST /users/@me/channels`, `GET /users/@me/relationships`                     |
| Голос               | `POST /channels/{id}/voice` → `{ url, token }` для LiveKit                           |
| Боты и команды      | `PUT /bots/@me/commands`, `POST /interactions/{id}/{token}/callback`                  |
| Вебхуки             | `POST /webhooks/{id}/{token}` (без авторизации)                                       |
| Инстанс             | `GET /instance` — название, режим регистрации, лимиты загрузок, включён ли голос       |

### Лимиты

Запросы ограничены по IP (300 в минуту в целом) и по действию: вход, регистрация, сообщения, модерация и так далее. Превышение — ответ `429` с кодом `RATE_LIMITED` и заголовком `Retry-After` (секунды). Медленный режим канала отвечает `429` с кодом `SLOWMODE`.

## Шлюз

WebSocket `wss://chat.example.com/api/v1/gateway`. Кадры — JSON вида `{ "op": …, "d": …, "t": …, "s": … }`.

| op | Направление | Название         | Что значит                                                         |
| -- | ----------- | ---------------- | ------------------------------------------------------------------ |
| 10 | сервер →    | Hello            | первый кадр; `d.heartbeatInterval` — интервал в миллисекундах      |
| 2  | → сервер    | Identify         | `{ "token": "…" }` — начать сессию (браузер шлёт `{}`, у него cookie) |
| 0  | сервер →    | Dispatch         | событие: `t` — тип, `s` — номер, `d` — данные                      |
| 1  | → сервер    | Heartbeat        | `d` — последний полученный `s` (или `null`); слать каждые полинтервала |
| 11 | сервер →    | HeartbeatAck     | heartbeat получен                                                  |
| 3  | → сервер    | PresenceUpdate   | `{ "status": "online" | "idle" | "dnd" | "invisible" }`            |
| 6  | → сервер    | Resume           | `{ "sessionId": "…", "seq": N }` — продолжить оборванную сессию    |
| 7  | сервер →    | Reconnect        | переподключитесь и сделайте Resume                                 |
| 9  | сервер →    | InvalidSession   | сессию не продолжить — снова Identify                              |

**Порядок:** подключиться → получить `Hello` → отправить `Identify` → получить событие `READY` со снимком состояния: пользователь, серверы с каналами и ролями, личные беседы, непрочитанное, кто в голосе, `sessionId`. Дальше — события и heartbeat.

**Обрыв:** переподключитесь и отправьте `Resume` с `sessionId` и последним `s`. Сервер дошлёт пропущенные события и пришлёт `RESUMED`. Если сессию не продолжить, придёт `InvalidSession`: начните с `Identify`.

Шлюз присылает события только по тому, что пользователь (или бот) может видеть. Скрытые каналы не попадают в события.

### События

| Группа        | События                                                                                  |
| ------------- | ---------------------------------------------------------------------------------------- |
| Сессия        | `READY`, `RESUMED`                                                                       |
| Сообщения     | `MESSAGE_CREATE`, `MESSAGE_UPDATE`, `MESSAGE_DELETE`, `MESSAGE_REACTION_ADD`, `MESSAGE_REACTION_REMOVE`, `POLL_UPDATE`, `TYPING_START`, `CHANNEL_ACK` |
| Серверы       | `GUILD_CREATE`, `GUILD_UPDATE`, `GUILD_DELETE`, `GUILD_EMOJIS_UPDATE`                    |
| Каналы        | `CHANNEL_CREATE`, `CHANNEL_UPDATE`, `CHANNEL_DELETE`                                     |
| Участники     | `GUILD_MEMBER_ADD`, `GUILD_MEMBER_UPDATE`, `GUILD_MEMBER_REMOVE`                         |
| Роли          | `GUILD_ROLE_CREATE`, `GUILD_ROLE_UPDATE`, `GUILD_ROLE_DELETE`                            |
| Люди          | `PRESENCE_UPDATE`, `USER_UPDATE`, `RELATIONSHIP_ADD`, `RELATIONSHIP_REMOVE`              |
| Личные беседы | `PRIVATE_CHANNEL_CREATE`, `PRIVATE_CHANNEL_UPDATE`, `PRIVATE_CHANNEL_DELETE`             |
| Голос         | `VOICE_STATE_UPDATE`, `VOICE_MOVE`                                                       |
| Боты          | `INTERACTION_CREATE`                                                                     |
| Уведомления   | `NOTIFICATION_SETTINGS_UPDATE`                                                           |
| Шифрование    | `E2EE_HANDSHAKE`, `E2EE_DEVICES_UPDATE`, `E2EE_APPROVAL_UPDATE`, `E2EE_REACTION_UPDATE`  |

Форма данных каждого события — `dispatchSchemas` в `packages/shared/src/gateway/gateway.ts`.

Пример полного клиента шлюза — [пример бота](Боты-и-вебхуки#пример-бота).
