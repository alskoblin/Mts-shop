# Учебный магазин · проверка выпуска 1.0.0

Десять сценариев на JUnit 5 охватывают сервис, HTTP API, H2 и Chromium. Итоги и ограничения приведены в [отчёте](Шаблон%20отчёта.md), приложенные результаты — в `evidence/`.

## Среда

macOS 15.6.1 (arm64), Temurin 21.0.12.1, Maven 3.9.9, Playwright Java 1.56.0. Команды выполняются из каталога с pom.xml.

```sh
mvn -B -ntp test-compile
mvn -B -ntp exec:java -Dexec.mainClass=com.microsoft.playwright.CLI -Dexec.args="install chromium"
java tools/RunChecks.java preflight
java tools/RunChecks.java full
java tools/RunChecks.java full
java tools/RunChecks.java smoke
```

RunChecks очищает target перед каждым запуском и сохраняет новый каталог в artifacts. Full включает 10 учебных и 3 технических сценария. Smoke включает UT02, API03 и UI01. Отчёт Allure последнего запуска можно открыть командой `mvn allure:serve`.

## Исследование и нагрузка

В первом терминале запустить приложение, во втором — LoadProbe. Локальный порт эксперимента — 18270.

```sh
mvn compile exec:java -Dexec.mainClass=ru.mts.itmo.finalwork.App -Dapp.port=18270
java tools/LoadProbe.java http://127.0.0.1:18270 100 2
```

Фактически для повторного нагрузочного прогона те же исходники скомпилированы javac 21 и запущены напрямую с H2 2.3.232 и Jackson 2.18.2, с отдельным экземпляром H2 для нагрузки. В локальных тестовых прогонах кэши Maven и Chromium вынесены за пределы проекта.

## GitLab CI

В корне сохранён штатный .gitlab-ci.yml. CHECK_MODE=full выполняет обычный прогон, CHECK_MODE=failure включает контролируемое падение pipelineSignal. Перед сдачей требуются ссылки и артефакты обеих jobs и последний успешный full. Для альтернативного CI условия сдачи согласуются с преподавателем.

Для запланированного перехода на GitHub добавлен workflow `.github/workflows/checks.yml`. В удалённый репозиторий следует поместить исходники с файлами CI в корне. Push запускает full, ручной запуск позволяет выбрать failure или full. После согласования альтернативного CI для отчёта нужны URL двух запусков, SHA и их скачанные артефакты. В Git приложены локальные отчёты из `evidence/`. Каталог `artifacts/` используется для новых прогонов и не попадает в Git. Чтобы открыть HTML Allure, подайте содержимое каталога отчёта через локальный HTTP-сервер.
