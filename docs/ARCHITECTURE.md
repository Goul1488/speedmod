# Архитектура (CLEO)

Lua не используется: 2.10 работает с AML и CLEO, MonetLoader здесь не нужен. Все работы пишутся как CLEO-скрипты (исходник `.txt`, компилируется в `.cs`).

## Файлы
- `test.txt` — проверка загрузки (этап 1);
- `core.txt` — глобальные переменные, состояния, деньги;
- `jobs/speedbox.txt`, `jobs/nightcab.txt`, `jobs/pitstop.txt`, `jobs/cashguard.txt`, `jobs/cityrescue.txt` — по одной работе на файл;
- `menu.txt` — выбор работы у маркера (через touch).

## Состояния работы
`idle → briefing → active → success | fail → cooldown → idle`

## Общие механизмы
- Общая переменная `job_state` и таймер `job_timer`;
- деньги: через игровой счётчик денег (опкод TODO);
- сохранение: через CLEO-сохранение, которое уточняем по документации (TODO);
- HUD: текст и таймер через опкоды вывода (TODO).

## Что не проверено
Каждый опкод берём из `sa_mobile` ini (GTA_CLEOMod) или из Sanny Builder, по памяти не пишем.
