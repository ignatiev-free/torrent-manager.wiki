# Installation

## Требования

- qBittorrent с включённым Web UI;
- Java 25 или Docker;
- постоянный каталог для JAR, журналов и данных;
- доступ к SMTP, если нужны письма.

## Docker Compose

Скопируйте `.env.example` в `.env` и задайте как минимум:

```dotenv
APP_DIR=/absolute/path/to/torrent-manager
QBITTORRENT_URL=http://nas-host:8080
QBITTORRENT_USERNAME=replace-me
QBITTORRENT_PASSWORD=replace-me
TORRENT_MANAGER_DRY_RUN=true
TZ=Europe/Moscow
```

Соберите приложение и запустите контейнер:

```shell
./gradlew clean test bootJar
docker compose up -d
```

На Windows используйте `gradlew.bat`.

## Каталоги

Compose подключает:

```text
/app/torrent-manager.jar — приложение
/app/logs               — журналы
/app/data               — постоянное состояние
```

Каталог `data` обязателен для корректного восстановления cooldown, мониторинга, аналитики и границ отчётного периода.

## Проверка

```text
GET http://nas-host:8091/actuator/health
```

Ожидаемый ответ содержит `"status":"UP"`.

В логах должны появиться успешный запуск, выбранный профиль скорости и результат первого опроса qBittorrent.

## Переход в боевой режим

После проверки dry-run измените:

```dotenv
TORRENT_MANAGER_DRY_RUN=false
```

Перезапустите только Torrent Manager. qBittorrent останавливать не требуется.

Полный перечень параметров: [[Configuration]]. Безопасное обновление: [[Backup and rollback]].
