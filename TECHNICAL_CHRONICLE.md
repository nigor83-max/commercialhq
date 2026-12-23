# Как я вернул Hermes Agent: техническая хронология без выдумок

Это не теория и не «лучшие практики». Ниже — то, что реально делалось на сервере, какие команды выполнялись, с какими ошибками столкнулись и чем они лечились. Секреты, токены, адреса, внутренние идентификаторы и клиентские данные замаскированы намеренно.

Дата основной работы: 19–23 декабря 2026.
Итог на 23 декабря 2026: gateway запущен, модель отвечает с инструментами, отчёты и помощник работают в Telegram и Битрикс24.

---

## 1. Что было на входе

| Параметр | Факт |
|---|---|
| Сервер | Собственный Linux-сервер, доступ по SSH с ключом: `ssh -i <private_key> <user>@<server>`, команды от `hermes` через `su - hermes -c '...'` |
| Версия Hermes | `Hermes Agent v1.0.7 (2026.9.24) · stable · local 364f6582025d` |
| Способ установки | `git`, директория `/home/hermes/.hermes/hermes-agent` |
| Python | `/home/hermes/.hermes/tools/python-3.14.9+20261021-linux-x64` |
| Сервис | `/home/hermes/.config/systemd/user/hermes-gateway.service`, `hermes gateway run`, пользователь `hermes` |
| Модель | `openai/gpt-6-luna` через VyborAI (`https://vyborai.ru/api/v1`, `api_mode: chat_completions`) |
| Ключ модели | `HERMES_CUSTOM_VYBORAI_API_KEY` в `/home/hermes/.hermes/.env` |
| Telegram | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_ALLOWED_USERS`, `TELEGRAM_HOME_CHANNEL` в том же `.env` |
| Профиль | `commercialhq`, правила в `SOUL.md` |
| Битрикс24 | вебхук в `~/.hermes/bitrix-webhook.json` (права `600`, владелец `hermes:hermes`), SCOPE `crm,im,tasks,user` |

Рабочий `config.yaml` (секрет заменён):

```yaml
_config_version: 59
model:
  provider: custom
  default: openai/gpt-6-luna
  base_url: https://vyborai.ru/api/v1
  key_env: HERMES_CUSTOM_VYBORAI_API_KEY
  api_mode: chat_completions
platform_toolsets:
  cli:
    - code_execution
    - file
    - memory
    - skills
    - terminal
    - web
  telegram:
    - code_execution
    - file
    - memory
    - skills
    - terminal
    - web
gateway:
  multiplex_profiles: true
approvals:
  destructive_slash_confirm: false
onboarding:
  seen:
    busy_input_prompt: true
```

---

## 2. Главная ошибка: HTTP 409 `no_eligible_route`

### Симптом
При запросе с инструментами агент падал:

```
openai.ConflictError: Error code: 409 -
{'error': {'code': 'no_eligible_route',
           'message': 'Нет квалифицированного маршрута, соответствующего политике.'}}
```

Без инструментов тот же запрос проходил. Логи шлюза подтверждали:

```
{"trace_id": "...", "method": "POST", "path": "/api/v1/chat/completions",
 "code": "no_eligible_route", "status": 409, "event": "request_rejected"}
```

### Что я проверил (read-only, без правки прода)
Через код приложения в контейнере шлюза запустил диагностику `qualification_reason()`:

```
ROUTE_ID <route_id>
STATUS ACTIVE PROVIDER <provider>
QUALIFICATION_REASON: None
STORED caps_hash: <hash>
COMPUTED caps_hash: <hash>
STORED cred_gen: 1 CURRENT: 1
quality_samples: 3 reliability_samples: 3
```

Вывод: **qualification была полностью валидна**, `capabilities_hash` совпадал, `quality_score = 1`, `benchmark_route_scores` по `chat` = 1. Никакой «переподписи» не требовалось.

### Настоящая причина
Прямой probe через `https://vyborai.ru/api/v1/chat/completions` с тем же ключом дал точную картину:

| Тело запроса | Результат |
|---|---|
| `tools` | `OK` |
| `tools + tool_choice` | `OK` |
| `tools + parallel_tool_calls` | `OK` |
| `tools + reasoning_effort` | `OK` |
| `response_format: json_object` | `no_eligible_route` (409) |
| `tools + response_format` | `no_eligible_route` (409) |

Причина в коде шлюза: `structured_required=bool(response_format)`, а ни один `ACTIVE`-маршрут на проекте не имел `capabilities.structured = true`. Агент Hermes в служебных (auxiliary) запросах добавляет `response_format` (`json_object` / `json_schema`) — и роутер отклонял запрос.

### Ложный шаг, который надо описать честно
Сначала я ошибочно решил, что виноваты инструменты, и обнулил Telegram-набор:

```yaml
platform_toolsets:
  telegram: []
```

409 исчез, но бот потерял доступ к CRM и стал бесполезным. Правильная реакция владельца была резкой и справедливой: «Поскольку tools убраны, агент не может сам лезть в CRM — тогда зачем мне Hermes вообще?». После этого я вернул инструменты и нашёл настоящую причину.

### Лечение
Прод VyborAI **не менял**. Сделал точечный патч локального кода Hermes с бэкапом:

```bash
cd /home/hermes/.hermes/hermes-agent
cp agent/auxiliary_structured_output.py \
   agent/auxiliary_structured_output.py.bak-20261221-vyborai
python3 -m py_compile agent/auxiliary_structured_output.py
```

В `agent/auxiliary_structured_output.py` внутри `without_unsupported_response_format()` добавлено:

```python
# VyborAI gateway: no active route advertises `structured`, so any
# response_format makes the gateway return 409 no_eligible_route. Drop it
# for this custom endpoint even on the first call — prompt compliance is
# the fallback, not a hard JSON schema.
vyborai_endpoint = bool(base_url and "vyborai.ru" in str(base_url))
known_unsupported = (
    vyborai_endpoint
    or format_type in _profile_unsupported_formats(provider, base_url)
    or (_route_key(provider, base_url), str(model or ""), format_type) in _REJECTED_ROUTES
)
```

Перезапуск:

```bash
su - hermes -c 'hermes gateway stop'
su - hermes -c 'hermes gateway start'
su - hermes -c 'hermes gateway status'
```

Проверка после патча (с инструментами): запрос по номеру реальной задачи — агент сам достал из CRM данные клиента, контактное лицо, сумму сделки, счёт и срок отгрузки, дал вывод «позвонить контакту». 409 больше нет.

Дополнительно: на проекте VyborAI действует жёсткий лимит **12 tools на запрос** (409 при превышении).

---

## 3. Ошибки Битрикс24 и как их обошли

| Проблема | Факт | Решение |
|---|---|---|
| `tasks.task.list` | HTTP 401 `insufficient_scope`, хотя `app.info` показывает SCOPE `["crm","im","tasks","user"]` | Не использовать. Рабочий источник — `crm.activity.list` |
| `tasks.get` / `tasks.tasks` | HTTP 404 `ERROR_METHOD_NOT_FOUND` | Не использовать |
| Пагинация `crm.activity.list` | «Залипает» и повторяет одни и те же ID. Из-за этого отчёт показывал **573 просрочки**, а реально было **3** | Дедупликация по `ID`, `order: {"ID":"ASC"}`, остановка, если новая страница не добавила ни одного нового ID |
| `user.search` | 115 пользователей, лимит 100 | Пагинация |
| Суммы сделок | Не приходят в majorsense в основном запросе | Отдельный запрос с фильтром `>OPPORTUNITY:0` |
| `im.message.add` | `DIALOG_ID:"<numeric_id>"` → `USER_NOT_FOUND` | Нужен префикс: `"chat<numeric_id>"` |
| Приватный username в Telegram | Telegram API не резолвит username (только публичные каналы) | Использовать Битрикс IM с числовым `DIALOG_ID` |
| Чтение истории чата | `im.message.get`, `im.history`, `im.dialog.messages`, `im.message.list` → 404 | Рабочий метод `im.dialog.messages.get` с `DIALOG_ID` |
| Проверка доставки | — | `im.recent.list` |

Статусы `crm.activity.list`: `COMPLETED=N` + `STATUS=1` = активные; `PROVIDER_TYPE_ID` = `TODO`, `TASKS_TASK`, `MEETING`, `EMAIL_COMPRESSED`.

**Отдельное правило владельца:** активности `EMAIL_COMPRESSED` не трогать — там роботы сами перераспределяют почту. В отчётах и помощнике учитываются только `TODO / TASKS_TASK / MEETING`.

---

## 4. Approval-окна в Telegram: вторая реальная боль

### Симптом
На вопрос «посмотри есть ли пропущенные в чате?» в Telegram выскочила карточка:

```
⚠ Hermes wants to run a command that needs your...
Why it was flagged: script execution via -e/-c flag
If you don't answer within 5 minutes it will NOT run.
[Allow Once] [Session] [Always] [Deny]
```

Агент сам придумал `python3 -c '...'` для чтения истории чата, и система безопасности поставила команду на подтверждение. В однозапросном режиме (`-q`) такое вообще блокируется:

```
BLOCKED: Command flagged as dangerous (script execution via -e/-c flag)
but single-query mode (-q) runs without a user present to approve it.
```

### Зависшая сессия
Пока Approval не отвечен, gateway отказывается перезапускаться:

```
✗ Refusing to stop the gateway: 1 live session(s) would be interrupted.
  • chat turn agent:main:telegram:dm:... pid ..., running 5m13s [model openai/gpt-6-luna, tool terminal]
  Let them finish, or interrupt them deliberately:
    hermes gateway stop --yes
```

Прервал только зависшую сессию и перезапустил:

```bash
su - hermes -c 'hermes gateway stop --yes'
su - hermes -c 'hermes gateway start'
```

### Лечение
Вместо того чтобы выключать безопасность (YOLO), подготовил **готовые read-only скрипты** и запретил агенту самому придумывать код:

- `urgent_tasks.py` — срочные и просроченные задачи;
- `check_chats.py` — последние/пропущенные сообщения в чатах;
- `my_tasks.py` — полный отчёт «Мои задачи»;
- `bitrix_digest.py` — утренний/вечерний дайджест воронки.

В `SOUL.md` и `skills/productivity/my-tasks/SKILL.md` прописано:

> НИКОГДА не запускай `python3 -c`, `python3 -e` или heredoc — это вызывает окно подтверждения. Используй готовые скрипты и передавай вывод в `hermes send --to telegram --file -`.

Проверка после фикса: на вопрос «посмотри есть ли пропущенные в чате?» агент ответил, что нашёл последние сообщения, и отправил список владельцу в Telegram — **нового approval-окна не было**.

---

## 5. Что реально собрано и работает

### Скрипты (`/home/hermes/.hermes/scripts/`)
| Файл | Назначение |
|---|---|
| `bitrix_digest.py` | Утренний/вечерний дайджест: воронка 16, периоды, координатор/РОП, закупки, ИИ-вывод, доставка в Telegram + Битрикс |
| `my_tasks.py` | Отчёт «Мои задачи»: только `RESPONSIBLE_ID=<owner_id>`, дедупликация, без почты, доставка **только владельцу** (Telegram + личный чат Битрикс) |
| `urgent_tasks.py` | Срочные/просроченные задачи, дедупликация, без почты |
| `check_chats.py` | Последние сообщения по `im.recent.list` |
| `manager_digest.py` | Старый дайджест менеджера |

Все скрипты к CRM **read-only**. Запись в чаты Битрикс (`im.message.add`) разрешена только по явной команде владельца; в отчётах используется для доставки по расписанию.

### Cron (`hermes cron create`, режим `no-agent --no-wrap-response`, `Europe/Moscow`, `--deliver telegram:<owner_id>`)
Активные (`enabled: true`, `Europe/Moscow`, `--deliver telegram:<owner_id>`):

| ID | Задача | Расписание | Скрипт |
|---|---|---|---|
| `a00382654d19` | Битрикс24 утро 8:00 | `0 8 * * 1-5` | `bitrix_digest.py` (`HERMES_DIGEST_MODE=morning`) |
| `5537f943f776` | Битрикс24 вечер 18:00 | `0 18 * * 1-5` | `bitrix_digest.py` |
| `ba452c4b700b` | Мои задачи (8:00) | `0 8 * * 1-5` | `my_tasks.py` |
| `76aafedf084c` | Дайджест менеджера (9:00) | `0 9 * * 1-5` | `manager_digest.py` |

Приостановлен (`enabled: false`): `197a0e05f019` «Битрикс24 дайджест (9:00 по будням)» — `bitrix_digest.py`, старый график до перехода на 8:00/18:00.

### Навык
`/home/hermes/.hermes/skills/productivity/my-tasks/SKILL.md` — режим личного помощника: по номеру задачи/сделки или тексту собирает факты, готовит проект, отправляет в Telegram владельцу, **в Битрикс/клиенту не пишет без «отправь»**, в конце даёт вывод «кому звонить».

### Правила в `SOUL.md`
- Отвечать по-русски, коротко.
- Не трогать прод-стеки, 1С, клиентские данные; перед правкой конфига — бэкап.
- Не публиковать ничего без явной команды «публикуй».
- Telegram только по `TELEGRAM_ALLOWED_USERS`.
- Не вызывать `tasks.task.list`, не делать curl к Битрикс, не запускать `python3 -c`/heredoc.
- Почту (`EMAIL_COMPRESSED`) не трогать.
- Отправлять в чаты только после «отправь».

### Бэкапы перед правками
```
/home/hermes/.hermes/config.yaml.bak-20261219
/home/hermes/.hermes/config.yaml.bak-20261221-helper
/home/hermes/.hermes/SOUL.md.bak-20261219-122301
/home/hermes/.hermes/hermes-agent/agent/auxiliary_structured_output.py.bak-20261221-vyborai
```

---

## 6. Проверочные команды, которые реально использовались

```bash
# SSH с Windows
ssh -i <private_key> <user>@<server>

# От имени пользователя hermes
su - hermes -c 'hermes --version'
su - hermes -c 'hermes gateway status'
su - hermes -c 'hermes gateway stop --yes'
su - hermes -c 'hermes gateway start'
su - hermes -c 'hermes cron list'
su - hermes -c 'hermes skills list'
su - hermes -c 'hermes send --to telegram --file - --json'

# Отправка вывода скрипта в Telegram одной командой
python3 /home/hermes/.hermes/scripts/urgent_tasks.py | hermes send --to telegram --file -

# Проверка синтаксиса перед запуском
python3 -m py_compile /home/hermes/.hermes/scripts/urgent_tasks.py

# Живой тест агента без Telegram (не искажает сессию владельца)
printf 'Номер задачи <task_id>. Что по ней?' | su - hermes -c 'hermes chat --query-file - -Q'

# Однострочный тест модели (oneshot)
su - hermes -c 'hermes -z "Ответь одним словом: работает"'
```

Кириллицу в удалённые скрипты передавал через base64, чтобы не ловить искажение кавычек PowerShell/SSH:

```powershell
$b64 = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes($script))
$b64 | ssh -i <private_key> <user>@<server> "base64 -d | bash"
```

---

## 7. Прочие ошибки, встретившиеся по пути

- **Ложный диагноз про qualification.** Проверка показала `QUALIFICATION_REASON: None` и совпадающий `capabilities_hash`; прод не трогали. Урок: сначала измерять, потом чинить.
- **`hermes chat --profile commercialhq`** в одном тесте дал 409; рабочим оказался default profile с тем же `config.yaml`.
- **Telegram API IPv4** периодически падал на `149.154.166.110` (`ConnectTimeout`), восстанавливался на `149.154.167.220` (sticky IPv4 path), gateway оставался жив.
- **Ошибка оператора:** локальную SSH-команду к VyborAI случайно завернули внутрь SSH на Hermes — там нет ключа, команда упала по таймауту. Правильно: подключаться к VyborAI напрямую с рабочей машины.
- **Искажение кавычек** PowerShell при `docker exec ... --format "{{.Names}}"`: передавать команды через base64-файл.

---

## 8. Краткий чек-лист восстановления

1. Подключиться по SSH к серверу, работать от `hermes`.
2. Проверить `hermes --version`, `hermes gateway status`, `config.yaml`, `.env` (имена переменных, не значения).
3. Проверить модель прямым запросом к `/chat/completions` с `tools` и отдельно с `response_format`.
4. Если `no_eligible_route` только при `response_format` — патчить `auxiliary_structured_output.py`, не отключая tools и не трогая прод.
5. Проверить API Битрикс24: не `tasks.task.list` (401), а `crm.activity.list` с дедупликацией; не `im.history`, а `im.dialog.messages.get`.
6. Вынести частые запросы в готовые скрипты и запретить агенту `python3 -c`/heredoc, чтобы не ловить approval-окна.
7. Перезапустить gateway (`stop --yes`, только если висит approval-сессия) и проверить живой запрос из Telegram.

---

Готовый промт для передачи любой ИИ-модели лежит рядом: `PROMPT.md` (внутренняя версия с конкретными идентификаторами — перед публикацией тоже замаскировать).
