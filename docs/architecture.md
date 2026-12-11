# Архітектура агента

## 1. Які проблеми вирішує агент

Агент `build-engineer` автоматизує створення та перевірку невеликого кросплатформного Rust/Cargo-проєкту Hello World. Він об'єднує scaffold вихідного коду, конфігурацію збірки й тестів та GitHub Actions для Windows, Linux і macOS в узгоджений, повторюваний процес.

Такий поділ зменшує ручні помилки в Cargo-конфігурації, тестах, CI-скриптах і workflow, а фінальна команда `check` дає явний результат перевірки проєкту.

## 2. Skills та їхня відповідальність

| Skill | Відповідальність |
|---|---|
| `project-scaffold` | Створює джерельні файли Rust для `hello`: бібліотеку з `add` та виконуваний файл Hello World; створює потрібні каталоги й README, якщо його немає. |
| `build-and-test` | Налаштовує `Cargo.toml`, інтеграційний тест `basic_addition`, генерує `Cargo.lock`, створює `ci.sh` і `ci.bat`, збирає та тестує проєкт і копіює бінарник у `dist/`. |
| `github-actions` | Створює `.github/workflows/ci.yml` з матрицею Ubuntu, Windows і macOS; workflow викликає відповідний CI-скрипт і завантажує `dist/` як artifact. |

Skills є спеціалізованими інструкціями для окремих етапів, а не самостійними користувацькими командами.

## 3. Команди, доступні користувачу

| Команда | Призначення |
|---|---|
| `/git-init` | Перевіряє Git-репозиторій, створює або доповнює `.gitignore` та показує Git-статус. |
| `/create-project` | Запускає scaffold для Rust-проєкту з назвою `hello`. |
| `/create-build` | Налаштовує Cargo, тестування та скрипти збірки й CI. |
| `/create-actions` | Створює GitHub Actions workflow для трьох операційних систем. |
| `/check` | У режимі читання перевіряє конфігурацію, файли, збірку, тести та CI; виводить PASS/FAIL. |
| `/init` | Оркеструє всі попередні команди у визначеному порядку та формує підсумковий звіт. |

## 4. Дані між етапами

```mermaid
flowchart LR
    A["language=Rust<br/>project_name=hello"] --> B["project-scaffold<br/>src/lib.rs<br/>src/main.rs"]
    B --> C["build-and-test<br/>Cargo.toml<br/>Cargo.lock<br/>tests/test_basic.rs"]
    C --> D["ci.sh / ci.bat<br/>release build + tests<br/>copy binary to dist/"]
    D --> E["github-actions<br/>ci.yml matrix<br/>run script + upload dist/"]
```

- `project-scaffold` приймає `language=Rust` і `project_name=hello`. Він створює `src/lib.rs` з `pub fn add(a: i32, b: i32) -> i32` та `src/main.rs`, який друкує `Hello, World!` і використовує `hello_lib::add`.
- `build-and-test` використовує ці точки входу й задає у `Cargo.toml` бібліотечний crate `hello_lib` та бінарний target `hello`. Також додає `tests/test_basic.rs` з тестом `basic_addition` і генерує `Cargo.lock` командою Cargo.
- `ci.sh` та `ci.bat` виконують release-збірку й тести, після чого копіюють виконуваний файл у `dist/`. У Windows бінарник має розширення `.exe`.
- `ci.yml` не дублює команди Rust: він вибирає потрібний скрипт для ОС з матриці та завантажує вміст `dist/` як artifact.
- На початку `/git-init` додає правила ігнорування build-артефактів, зокрема `target/` і `dist/`.

## 5. Обробка помилок в оркестраторі `init`

`/init` читає та виконує кроки послідовно: `/git-init` → `/create-project` → `/create-build` → `/create-actions` → `/check`. Після кожного з перших чотирьох кроків він перевіряє результат відповідно до prompt цього кроку.

Якщо крок завершується помилкою або не може підтвердити обов'язковий результат, оркестратор зупиняється, не запускає наступні кроки та повідомляє номер кроку, причину, невдалу команду чи перевірку і необхідне виправлення. Невиконані наступні кроки позначаються `SKIPPED` у звіті. Загальний статус `PASSED` можливий лише після успішного `check` зі статусом `PASSED`; інакше підсумок — `FAILED`.

Повторне виконання не повинно дублювати секції, тести, кроки workflow або правила `.gitignore`, а наявні файли не перезаписуються мовчки.

## 6. Відповідність файлів ролям

| Роль | Каталог | Файли |
|---|---|---|
| Agent | `.github/agents/` | `build-engineer.agent.md` визначає роль, дозволені інструменти, skills, команди, робочі правила та критерії завершення. |
| Skills | `.github/skills/` | `project-scaffold/SKILL.md`, `build-and-test/SKILL.md`, `github-actions/SKILL.md` описують спеціалізовані етапи. |
| Commands | `.github/prompts/` | `git-init.prompt.md`, `create-project.prompt.md`, `create-build.prompt.md`, `create-actions.prompt.md`, `check.prompt.md`, `init.prompt.md` визначають доступні користувачу команди та їхню оркестрацію. |

## 7. Формат VS Code Copilot

Конфігурація використовує формат VS Code Copilot: custom agent у `.github/agents/`, prompt files у `.github/prompts/` та agent skills у `.github/skills/`. Це дозволяє розділити постійну роль агента, користувацькі команди й контекстні інструкції для окремих задач.