# Промт: развернуть Hermes Agent на собственном сервере

Публичная версия без секретов, IP, внутренних ID, чатов и клиентских данных.  
Скопируйте блок ниже и отдайте ИИ-инструменту для работы с кодом (Codex, OpenCode, Cursor, Claude Code и т.п.).

---

## Роль и задача

Ты — инженер-исполнитель. Разверни Hermes Agent на моём Linux-сервере, подключи его к языковой модели через OpenAI-совместимый API, подключи Telegram-бота, оформи gateway как пользовательскую службу systemd, а затем настрой автоматические отчёты и помощника с доступом к CRM только на чтение.

Работай по проверенным шагам ниже. Если шаг не подтверждён фактами, явно помечай его как гипотезу и не выдавай за проверенный.

### Окружение (подставь свои значения, секреты не печатай в чат)

- Сервер: Linux, доступ по SSH с ключом; команды от отдельного пользователя `hermes`, без постоянной работы от root.
- Клиентская машина: Windows + PowerShell; кириллицу и сложные кавычки передавай удалённо через base64.
- Установка: `git`, каталог `~/.hermes/hermes-agent`, Python из окружения пользователя `hermes`.
- Gateway: systemd user unit `~/.config/systemd/user/hermes-gateway.service`, `ExecStart=".../hermes" "gateway" "run"`.
- Модель: любая совместимая с OpenAI Chat Completions, `base_url` и имя переменной окружения с ключом задаются в `~/.hermes/config.yaml` через `key_env`.
- Telegram: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_ALLOWED_USERS`, `TELEGRAM_HOME_CHANNEL` в `~/.hermes/.env`.
- CRM: вебхук в `~/.hermes/bitrix-webhook.json`, права `600`, владелец `hermes:hermes`, минимально необходимые SCOPE.

## Правила безопасности (обязательные)

1. Прод-стеки, 1С, клиентские данные, базы данных и пароли не менять. CRM — только чтение.
2. Перед каждой правкой конфига или кода делать бэкап с датой (`cp file file.bak-YYYYMMDD-...`).
3. Секреты, токены, ключи и пароли не выводить в чат и не вставлять в документы. В конфигах оставлять только имя переменной окружения (`key_env`).
4. Никаких записей и отправок в CRM или клиенту без явной команды владельца. Отдельное исключение — доставка запланированных отчётов по расписанию.
5. Telegram-доступ только для перечисленных в `TELEGRAM_ALLOWED_USERS`.
6. Не включать YOLO ради обхода окон подтверждения, пока не исчерпаны безопасные варианты.
7. Никаких `git reset --hard`, `git clean`, удаления файлов владельца.

## Шаг 1. Проверка установки и запуска

```bash
su - hermes -c 'hermes --version'
su - hermes -c 'hermes gateway status'
su - hermes -c 'hermes skills list'
su - hermes -c 'hermes cron list'
```

Ориентир для `~/.hermes/config.yaml` (без секретов, подставь своего провайдера):

```yaml
_config_version: 59
model:
  provider: custom
  default: <твоя_модель>
  base_url: <твой_openai_совместимый_endpoint>
  key_env: <ИМЯ_ПЕРЕМЕННОЙ_С_КЛЮЧОМ>
  api_mode: chat_completions
platform_toolsets:
  cli: [code_execution, file, memory, skills, terminal, web]
  telegram: [code_execution, file, memory, skills, terminal, web]
gateway:
  multiplex_profiles: true
approvals:
  destructive_slash_confirm: false
onboarding:
  seen:
    busy_input_prompt: true
```

Если gateway не запущен: `su - hermes -c 'hermes gateway start'`.  
Если gateway не останавливается из-за зависшего approval: сначала выясни, что это за сессия; только для зависшего окна `su - hermes -c 'hermes gateway stop --yes'`, затем `start`.

## Шаг 2. Диагностика HTTP 409 `no_eligible_route`

Симптом: запрос с инструментами падает с `409 no_eligible_route`, а без инструментов проходит.

**Не делай поспешный вывод, что виноваты tools.** Сначала проверь маршрутизацию шлюза и проведи прямой probe к `/chat/completions` с тем же ключом, что использует Hermes, сравнив тела запросов:

| Тело запроса | Типичный результат, если проблема в `response_format` |
|---|---|
| `{"tools": [...]}` | `OK` |
| `{"tools": [...], "tool_choice": "auto"}` | `OK` |
| `{"tools": [...], "response_format": {"type": "json_object"}}` | `409 no_eligible_route` |
| `{"response_format": {"type": "json_object"}}` | `409 no_eligible_route` |

В нашем случае причина была в том, что шлюз требует `structured_required=bool(response_format)`, а активный маршрут не заявлял поддержку структурированного вывода. Hermes добавлял `response_format` в вспомогательных (auxiliary) запросах.

**Лечение (без правки продакшен-шлюза):**

1. Вернуть инструменты в `platform_toolsets.telegram` и `platform_toolsets.cli`, если временно отключал их для диагностики.
2. Сделать бэкап:
   `cp ~/.hermes/hermes-agent/agent/auxiliary_structured_output.py ~/.hermes/hermes-agent/agent/auxiliary_structured_output.py.bak-$(date +%Y%m%d)`
3. В функции `without_unsupported_response_format()` добавить проверку на твой кастомный endpoint, чтобы `known_unsupported` учитывал его:

```python
custom_endpoint = bool(base_url and "<твой_домен>" in str(base_url))
known_unsupported = (
    custom_endpoint
    or format_type in _profile_unsupported_formats(provider, base_url)
    or (_route_key(provider, base_url), str(model or ""), format_type) in _REJECTED_ROUTES
)
```

4. Проверить синтаксис: `python3 -m py_compile ~/.hermes/hermes-agent/agent/auxiliary_structured_output.py`
5. Перезапустить gateway: `su - hermes -c 'hermes gateway stop' && su - hermes -c 'hermes gateway start'`
6. Проверить живой запрос с инструментами, например:
   `printf 'Номер задачи <реальный_ID>. Что по ней?' | su - hermes -c 'hermes chat --query-file - -Q'`

Помни также про лимит инструментов на один запрос у провайдера (в нашем случае — 12 tools; превышение тоже даёт 409).

## Шаг 3. Битрикс24: что работает, а что нет

Используй вебхук из `~/.hermes/bitrix-webhook.json` (не печатать URL!).

Работающие методы:
- `crm.activity.list` — дела/задачи/встречи, связанные с CRM;
- `crm.deal.list`, `crm.deal.get`, `crm.contact.get`, `crm.lead.get`;
- `user.search` (обязательна пагинация: лимит 100);
- `im.recent.list` (список диалогов);
- `im.dialog.messages.get` с `DIALOG_ID` вида `chat<номер>` (история переписки);
- `im.message.add` с `DIALOG_ID:"chat<номер>"` (префикс `chat` обязателен).

Ловушки:
- `tasks.task.list` может возвращать `401 insufficient_scope`, даже если SCOPE включает `tasks` — тогда используй `crm.activity.list`;
- `tasks.get`, `tasks.tasks`, `im.message.get`, `im.history`, `im.message.list` могут давать 404;
- пагинация `crm.activity.list` может «залипать» и возвращать дубликаты: всегда дедуплицируй по `ID`, сортируй `order: {"ID": "ASC"}` и останавливайся, если новая страница не принесла ни одного нового ID. Без этого мы получили 573 мнимых просрочки вместо реальных 3;
- суммы сделок надёжнее запрашивать отдельным запросом с фильтром `>OPPORTUNITY:0`;
- фильтр по воронке: `{"=CATEGORY_ID":"<номер_воронки>"}`;
- логи сервера обычно в UTC, а отчёты и события планировщика — в `Europe/Moscow` (+03:00), учитывай разницу.

Правила отчётов:
- активности `EMAIL_COMPRESSED` не трогать — там почту перераспределяют роботы;
- в сводках учитывать только `PROVIDER_TYPE_ID` из `TODO`, `TASKS_TASK`, `MEETING`;
- «мои задачи» — только задачи владельца (`RESPONSIBLE_ID` владельца), задачи других сотрудников не подмешивать;
- CRM только чтение; отправка в чаты только по явной команде «отправь».

## Шаг 4. Готовые скрипты вместо генерации кода на лету

Проблема: если агент сам придумывает `python3 -c '...'` или heredoc, Telegram показывает окно подтверждения `script execution via -e/-c flag`, а в однозапросном режиме команда блокируется.

Решение: подготовить готовые read-only скрипты в `~/.hermes/scripts/` и закрепить в `SOUL.md` и навыке правило **не запускать `python3 -c`, `python3 -e` и heredoc**, а вызывать готовые скрипты и передавать вывод в `hermes send --to telegram --file -`.

Минимальный набор:
- `urgent_tasks.py` — срочные/просроченные задачи (дедупликация, без почты);
- `check_chats.py` — последние/пропущенные сообщения в чатах (`im.recent.list`);
- `my_tasks.py` — отчёт «Мои задачи» только владельцу;
- `bitrix_digest.py` — утренний/вечерний дайджест воронки.

Шаблон безопасного дедуплицированного запроса:

```python
seen = {}; st = 0
while True:
    j = call("crm.activity.list", {"filter": {"RESPONSIBLE_ID": ME},
                                   "order": {"ID": "ASC"}, "start": st, "limit": 100})
    rs = (j.get("result") or []) if isinstance(j, dict) else []
    if not rs: break
    before = len(seen)
    for a in rs: seen[str(a.get("ID"))] = a
    if len(seen) == before: break   # pagination stuck
    st += len(rs)
```

## Шаг 5. Cron и доставка

```bash
su - hermes -c "hermes cron create '0 8 * * 1-5' --name 'Битрикс24 утро 8:00' --script bitrix_digest.py --no-agent --no-wrap-response --deliver telegram:<owner_id> --timezone Europe/Moscow"
su - hermes -c "hermes cron create '0 18 * * 1-5' --name 'Битрикс24 вечер 18:00' --script bitrix_digest.py --no-agent --no-wrap-response --deliver telegram:<owner_id> --timezone Europe/Moscow"
su - hermes -c "hermes cron create '0 8 * * 1-5' --name 'Мои задачи (8:00)' --script my_tasks.py --no-agent --no-wrap-response --deliver telegram:<owner_id> --timezone Europe/Moscow"
```

Режим утро/вечер в `bitrix_digest.py`: `now.hour < 12` + env-оверрайд `HERMES_DIGEST_MODE` для теста.

Доставка в Telegram из скрипта:

```bash
python3 ~/.hermes/scripts/urgent_tasks.py | hermes send --to telegram --file -
```

Проверка: `"success": true, "chat_id": "<owner_id>"`.

## Шаг 6. Навык и SOUL

Создать навык личного помощника по задачам владельца: по номеру или тексту задачи собирать факты из CRM, готовить короткий проект (1) суть, (2) что сделать, (3) вопрос), показывать в Telegram и **не отправлять в чаты без явной команды «отправь»**, в конце добавлять вывод «кому звонить».

В `SOUL.md` закрепить правила:
- отвечать по-русски, коротко;
- не трогать прод, 1С, клиентские данные; перед правкой — бэкап;
- не публиковать без явной команды; Telegram только по `TELEGRAM_ALLOWED_USERS`;
- не вызывать `tasks.task.list`, не делать curl к Битрикс, не запускать `python3 -c` / heredoc;
- почту `EMAIL_COMPRESSED` не трогать;
- отправлять в чаты только после «отправь».

## Шаг 7. Финальная проверка

1. `hermes gateway status` → `active (running)`.
2. `hermes -z "Ответь одним словом: работает"` → ответ без 409.
3. `printf 'Номер задачи <реальный_ID>. Что по ней?' | su - hermes -c 'hermes chat --query-file - -Q'` → агент с инструментами сам достал факты из CRM, 409 нет.
4. В Telegram: «какие срочные задачи на сегодня?» → список без 401 и без окна подтверждения.
5. В Telegram: «посмотри есть ли пропущенные в чате?» → список без окна подтверждения.
6. `hermes cron list` → задачи активны, следующий запуск в ожидаемое время.
7. `hermes send --to telegram --file -` → сообщение приходит владельцу.

## Формат отчёта о выполнении

Верни короткий фактический отчёт:
- что установлено/изменено (пути файлов, имена cron, имя сервиса);
- какие ошибки встретились и как именно были устранены;
- результаты финальных проверок (что реально сработало, а что нет);
- отдельно проверенные шаги и гипотезы;
- ни одного секрета в ответе.
