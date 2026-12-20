# cicd-arduino-manager

Arduino Manager Go GUI (Fyne) CI/CD with binaries in GitHub Releases (задание из `rurewa/imfua`, раздел DevOps/CI_CD).

## Навигация
- Сводный репозиторий решений: https://github.com/antafre/imfua-solutions
- Сводка DevOps/CI_CD: https://github.com/antafre/imfua-solutions/tree/main/DevOps/CI_CD
- Условие задания: https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/ArduinoManager.md

## Workflow
- [`.github/workflows/ci.yml`](./.github/workflows/ci.yml)

## Реальные запуски Actions
- Успешный run (тег v1.0.0): https://github.com/antafre/cicd-arduino-manager/actions/runs/50594820011
- Все runs: https://github.com/antafre/cicd-arduino-manager/actions

## Release
- v1.0.0: https://github.com/antafre/cicd-arduino-manager/releases/tag/v1.0.0

## Примечание
- Исходный `main.go` из методички содержал повреждённые символы (`©Item` вместо `&copyItem`) — исправлено для успешной сборки.
- Среда сборки/проверки headless: приложение собирается и публикуется, но окно GUI в CI не открывается (нет дисплея) — приложение запускается на машине пользователя.
