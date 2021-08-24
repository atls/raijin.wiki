# Инструкция по использованию

## Основные команды

### [actl lint](https://github.com/atls/tools/tree/master/actl/actl-lint)

eslint с использованием кастомного конфига ([built-in](https://github.com/atls/tools/tree/master/code/code-lint/rules))

### [actl typecheck](https://github.com/atls/tools/tree/master/code/code-typescript/src/config)

Надстройка над `tsc`, после выполнения команды нет никаких аутпут файлов. Его основная задача - проверить проект на наличие ошибок типов, а не сбилдить его

### [actl commit](https://github.com/atls/tools/tree/master/actl/actl-commit/src)

Запуск [commitizen](https://github.com/commitizen/cz-cli) мастера для создания коммитов

### [actl format](https://github.com/atls/tools/tree/master/actl/actl-format)

Надстройка над prettier, форматирует код по определенным [правилам](https://github.com/atls/tools/blob/master/code/code-format/src/config.ts). Правила не противоречат линтерским.

### [actl renderer](https://github.com/atls/tools/tree/master/actl/actl-renderer)

Надстройка над webpack. Через cli либо поднимает dev сервер, либо билдит проект используя [built-in конфиг](https://github.com/atls/tools/blob/master/code/code-service/src/webpack/webpack.config.ts)

Если на проекте уже есть вебпак конфиг - его можно сносить, ровно как и все остальное, необходимое для работы вебпака (в том числе и сам вебпак), рендерер предоставляет все из коробки.

**Примечание:** если что-то не работает - проблема у вас, в этом и есть основная идея подобных инструментов

