---
name: build-and-test
description: "Застосовуй, коли потрібно налаштувати Cargo manifest, юніт-тести, Cargo.lock, release-збірку або скрипти CI для наявних Rust-файлів src/lib.rs і src/main.rs."
---

# Rust Build and Test

Налаштуй збірку й перевірки Cargo-проєкту, коли вже існують `src/lib.rs` і `src/main.rs`.

## Вхід

- `src/lib.rs`
- `src/main.rs`

Перевір, що Cargo доступний перед запуском команд. Якщо `cargo` не знайдено, зупинись і повідом, що потрібне встановлення Rust через `rustup`.

## Вихід

Створи або налаштуй такі файли:

### `Cargo.toml`

Забезпеч точну конфігурацію пакетів:

```toml
[package]
name = "hello"
version = "0.1.0"
edition = "2021"

[lib]
name = "hello_lib"
path = "src/lib.rs"

[[bin]]
name = "hello"
path = "src/main.rs"
```

Перед редагуванням прочитай наявний `Cargo.toml`. Повторний запуск має бути ідемпотентним: не додавай дублікати `[package]`, `[lib]` або `[[bin]]`. Збережи інші потрібні налаштування; якщо наявні суперечливі значення не можна безпечно узгодити, повідом про конфлікт замість перезапису.

### Тест

Створи `tests/test_basic.rs`:

```rust
#[test]
fn basic_addition() {
    assert_eq!(hello_lib::add(2, 3), 5);
}
```

Не додавай копію тесту, якщо еквівалентний `basic_addition` уже існує.

### `ci.sh`

Створи Bash-скрипт із таким порядком дій:

```bash
#!/usr/bin/env bash
set -euo pipefail

cargo build --release
cargo test --release
mkdir -p dist
cp target/release/hello dist/hello
```

Зроби `ci.sh` виконуваним у робочому дереві та зафіксуй executable bit у Git:

```text
chmod +x ci.sh
git update-index --chmod=+x ci.sh
```

Виконуй команду Git лише в наявному Git-репозиторії. Не змінюй інші записи індексу.

### `ci.bat`

Створи Windows batch-скрипт, який після кожної команди перевіряє `%errorlevel%` і негайно повертає ненульовий код при помилці. Порядок команд:

1. `cargo build --release`
2. `cargo test --release`
3. Створити `dist/`, якщо каталогу ще немає.
4. Скопіювати `target\release\hello.exe` у `dist\hello.exe`.

Використовуй перевірку виду `if %errorlevel% neq 0 exit /b %errorlevel%` після кожної з цих команд. Не використовуй блоки дужок навколо команд, де розгортання `%errorlevel%` може відбутися завчасно.

### `Cargo.lock`

Згенеруй lock-файл командою `cargo build`. Не створюй і не редагуй його вручну.

## Ідемпотентність і наявні файли

- Перед записом перевір кожен цільовий файл.
- Якщо вміст уже відповідає вимогам, залиш його без змін.
- Якщо файл відрізняється, не перезаписуй його мовчки: повідом шлях і різницю, зберігши наявний вміст.
- Не дублюй секції `Cargo.toml` чи тест `basic_addition` при повторному запуску.
- Створи `dist/` перед копіюванням виконуваного файла.

## Перевірки

1. Запусти `cargo build`, щоб згенерувати `Cargo.lock`.
2. Запусти `cargo test` і підтвердь, що вивід містить `test basic_addition ... ok`.
3. Запусти `ci.sh` у Bash або `ci.bat` у Windows та перевір ненульовий код завершення у разі помилки.
4. Переконайся, що існує release-виконуваний файл і його копія в `dist/`: `target/release/hello` та `dist/hello` на Unix; `target\release\hello.exe` та `dist\hello.exe` на Windows.
5. Переконайся, що `ci.sh` має executable bit у Git.

## Типові помилки

- `cargo` не знайдено: Rust/Cargo не встановлено або не додано до `PATH`; потрібен `rustup`.
- Windows release-бінарник має розширення `.exe`; копіюй `hello.exe`, а не `hello`.
- `dist/` не існує: створи каталог перед копіюванням.
- В `Cargo.toml` дублюються секції: перевір файл перед редагуванням і узгодь наявні секції без повторного додавання.

## Приклад

Вхід:

```text
src/lib.rs існує
src/main.rs існує
```

Очікуваний результат після успішного налаштування та перевірок:

```text
Cargo.toml
Cargo.lock
tests/test_basic.rs
ci.sh
ci.bat
dist/hello (Unix) або dist/hello.exe (Windows)
```

У виводі `cargo test` є:

```text
test basic_addition ... ok
```