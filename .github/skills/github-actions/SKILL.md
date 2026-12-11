---
name: github-actions
description: "Застосовуй, коли потрібно створити або перевірити GitHub Actions CI для Rust-проєкту на Windows, Linux і macOS, використовуючи наявні ci.sh та ci.bat."
---

# GitHub Actions CI

Створи workflow для наявних скриптів `ci.sh` і `ci.bat`. Workflow має запускатися для `push` і `pull_request` у гілках `develop` та `master`.

## Вихід

Створи `.github/workflows/ci.yml` з одним job та матрицею трьох ОС. Використовуй цей шаблон:

```yaml
name: CI

on:
  push:
    branches:
      - develop
      - master
  pull_request:
    branches:
      - develop
      - master

jobs:
  build:
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Run CI script on Unix
        if: runner.os != 'Windows'
        shell: bash
        run: ./ci.sh

      - name: Run CI script on Windows
        if: runner.os == 'Windows'
        shell: cmd
        run: ci.bat

      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: hello-${{ matrix.os }}
          path: dist/
          if-no-files-found: error
```

Усі кроки `run` у workflow мають лише викликати `./ci.sh` або `ci.bat`. Не запускай у workflow `cargo`, `rustc` чи інші команди збірки напряму. Не додавай чутливих значень або посилань на них.

## Перевірки

- Перевір, що YAML синтаксично валідний: використовуй `actionlint`, якщо він доступний; інакше перевір парсером PyYAML, наприклад:

  ```text
  python -c "import yaml; yaml.load(open('.github/workflows/ci.yml', encoding='utf-8'), Loader=yaml.BaseLoader)"
  ```

- Переконайся, що матриця містить `ubuntu-latest`, `windows-latest` і `macos-latest`, а `fail-fast` дорівнює `false`.
- Переконайся, що тригери `push` і `pull_request` обмежені гілками `develop` та `master`.
- Переглянь кожен `run`: мають бути лише запуск `./ci.sh` для не-Windows із `shell: bash` і запуск `ci.bat` для Windows із `shell: cmd`.
- Переконайся, що artifact використовує `actions/upload-artifact@v4`, має унікальне ім'я `hello-${{ matrix.os }}`, завантажує `dist/` і задає `if-no-files-found: error`.
- Переконайся, що вміст `.github/workflows/ci.yml` не містить слів `token`, `password` або `secret` (без урахування регістру).
- Не заявляй про проходження workflow: локально можна перевірити YAML та структуру, але фактичний запуск відбувається в GitHub Actions.

## Типова помилка

Якщо `ci.sh` не має прав на виконання, Unix job завершиться помилкою. Переконайся, що скрипт виконуваний (`chmod +x ci.sh`) і executable bit збережено в Git (`git update-index --chmod=+x ci.sh`). Не замінюй виклик `./ci.sh` прямими командами Cargo у workflow.

## Приклад

Вхід:

```text
Створи GitHub Actions CI для наявних ci.sh і ci.bat.
Гілки: develop, master.
ОС: ubuntu-latest, windows-latest, macos-latest.
```

Очікуваний результат:

```text
.github/workflows/ci.yml
```

Workflow запускається для `push` і `pull_request` у вказаних гілках, викликає відповідний CI-скрипт на кожній ОС і завантажує `dist/` як artifact `hello-${{ matrix.os }}`. YAML проходить перевірку, а команди збірки не дублюються у workflow.