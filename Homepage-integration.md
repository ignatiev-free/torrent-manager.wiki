# Homepage integration

## Карточка qBittorrent

```yaml
- Загрузки:
    - qBittorrent:
        icon: qbittorrent.png
        href: http://nas-host:8080
        description: Торрент-клиент
        widget:
          type: qbittorrent
          url: http://nas-host:8080
          username: replace-me
          password: "{{HOMEPAGE_FILE_QBIT_PASSWORD}}"
          fields: [leech, download, seed, upload]
```

Пароль рекомендуется подключать через file secret, а не хранить в `services.yaml`.

## Статистика трафика

```yaml
    - Трафик qBittorrent:
        icon: qbittorrent.png
        description: Статистика передачи данных
        widget:
          type: customapi
          url: http://nas-host:8091/api/qbittorrent/traffic
          refreshInterval: 60000
          mappings:
            - field: downloadToday
              label: Скачано сегодня
            - field: uploadToday
              label: Отдано сегодня
            - field: downloadAllTime
              label: Скачано всего
            - field: uploadAllTime
              label: Отдано всего
```

## Torrent Manager и отчёт

```yaml
    - Torrent Manager:
        icon: mdi-download-circle
        description: Автоматизация загрузок
        server: my-docker
        container: torrent-manager

    - Отчёт Torrent Manager:
        icon: mdi-email-fast-outline
        href: http://nas-host:8091/reports
        description: Сформировать и отправить отчёт
```

Токен ручного отчёта не добавляется в Homepage. Пользователь вводит его на странице `/reports`.

После сохранения Homepage обычно перечитывает YAML автоматически. Проверьте HTTP 200 и отсутствие YAML errors в логах контейнера.
