# SpeedMod — 5 работ для GTA SA Android 2.10

Мод с пятью работами для одиночной игры: SpeedBox, Night Cab, Pit Stop, Cash Guard, City Rescue.

Статус: каркас. Игровые опкоды ещё не подтверждены, поэтому скрипты-работы содержат TODO.

## Среда
- GTA SA 2.10 (64-bit, ARM64), сборка AML + CLEO + FLA с libertycity.ru
- Скрипты CLEO: `/storage/emulated/0/cleo/sa/`
- Компиляция: GitHub Actions (Windows runner) + Sanny Builder 4 (CLI)
- Редактирование: Termux на телефоне, Git push

## Структура
- `docs/TZ.md` — техническое задание (5 работ, этапы)
- `docs/ARCHITECTURE.md` — архитектура под CLEO
- `docs/OPCODES_TODO.md` — список опкодов, которые нужно подтвердить
- `src/test.txt` — тестовый скрипт (этап 1)
- `src/jobs/*.txt` — заготовки работ (этапы 2–6)
- `.github/workflows/compile.yml` — сборка

## Порядок
1. Этап 1: тест загрузки. Собрать `test.cs`, положить в `cleo/sa/`, проверить сообщение.
2. Этап 2: каркас (состояния, деньги, таймер).
3. Этапы 3–6: работы по одной, начиная с SpeedBox.
4. Этап 7: баланс и полировка.

## Что уточнить перед первым запуском
- URL Sanny Builder 4 (`compile.yml`)
- режим SA Mobile через CLI (`compile.yml`)
- опкод вывода текста (`src/test.txt`, `docs/OPCODES_TODO.md`)
