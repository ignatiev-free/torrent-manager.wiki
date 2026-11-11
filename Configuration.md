# Configuration

Параметры из веб-панели сохраняются в `data/settings.properties` и имеют приоритет над исходными значениями только для сохранённых полей. Пустое поле пароля сохраняет прежний пароль. Рабочие пароли, `.env` и файл настроек храните вне Git.

В разделе «Очередь и скорость» лимиты считываются из qBittorrent и записываются обратно в него по кнопке применения. Изменения непосредственно в qBittorrent менеджер учитывает со следующего цикла. Порт, часовая зона и монтирования Docker задаются при развёртывании.

## qBittorrent и менеджер

| Переменная | Значение по умолчанию | Назначение |
|---|---:|---|
| `QBITTORRENT_URL` | — | Адрес Web UI qBittorrent |
| `QBITTORRENT_USERNAME` | — | Логин Web UI |
| `QBITTORRENT_PASSWORD` | — | Пароль Web UI |
| `TORRENT_MANAGER_DRY_RUN` | `true` | Запрещает реальные stop/start |
| `TORRENT_MANAGER_RETRY_COOLDOWN` | `20m` | Пауза до повторной попытки |
| `TORRENT_MANAGER_FAIR_ROTATION_SLOTS` | `1` | Число слотов для старых загрузок |
| `TZ` | `UTC` | Часовая зона контейнера |

Рекомендуется начать с одного слота ротации. Значение `2` подходит для большой накопившейся очереди. `0` отключает справедливую ротацию.

## Email

```dotenv
EMAIL_NOTIFICATIONS_ENABLED=true
EMAIL_SMTP_HOST=smtp.example.com
EMAIL_SMTP_PORT=465
EMAIL_SMTP_USERNAME=sender@example.com
EMAIL_SMTP_PASSWORD=application-password
EMAIL_SMTP_SSL=true
EMAIL_SMTP_STARTTLS=false
EMAIL_TO=recipient@example.com
EMAIL_NOTIFICATION_TEST_ENDPOINT_ENABLED=false
```

Используйте отдельный пароль приложения. Для порта 465 обычно включается SSL; для 587 чаще используется STARTTLS.

## Предупреждение об остановке скорости

```dotenv
DOWNLOAD_STALL_ALERT_ENABLED=true
DOWNLOAD_STALL_ALERT_POLL_INTERVAL=1m
DOWNLOAD_STALL_ALERT_INITIAL_DELAY=2m
DOWNLOAD_STALL_ALERT_ZERO_SPEED_THRESHOLD=10KB
DOWNLOAD_STALL_ALERT_AFTER=20m
DOWNLOAD_STALL_ALERT_RECOVERY_SPEED=100KB
DOWNLOAD_STALL_ALERT_RECOVERY_WINDOW=2m
```

## Аналитика

```dotenv
TORRENT_ANALYTICS_ENABLED=true
TORRENT_ANALYTICS_POLL_INTERVAL=1m
TORRENT_ANALYTICS_NO_PROGRESS_AFTER=3d
TORRENT_ANALYTICS_NO_SEEDS_AFTER=3d
TORRENT_ANALYTICS_NEAR_COMPLETE_PROGRESS=0.95
TORRENT_ANALYTICS_NEAR_COMPLETE_STALLED_AFTER=1d
TORRENT_ANALYTICS_MAX_UNPRODUCTIVE_ATTEMPTS=5
TORRENT_ANALYTICS_FORCED_STALLED_AFTER=6h
TORRENT_ANALYTICS_OLD_TORRENT_AFTER=14d
TORRENT_ANALYTICS_OLD_TORRENT_PROGRESS=0.10
TORRENT_ANALYTICS_STALLED_SPEED_THRESHOLD=10KB
```

## Отчёты

```dotenv
DAILY_REPORT_ENABLED=true
DAILY_REPORT_TIME=09:00
DAILY_REPORT_POLL_INTERVAL=1m
DAILY_REPORT_MAX_CURRENT_ITEMS=20
DAILY_REPORT_MAX_ATTENTION_ITEMS=20
REPORTS_MANUAL_ENABLED=true
REPORTS_MANUAL_TOKEN=replace-with-a-long-random-secret
REPORTS_MANUAL_COOLDOWN=5m
```

`DAILY_REPORT_ENABLED=true` требует включённого и корректно настроенного email-канала. `REPORTS_MANUAL_ENABLED` и `REPORTS_MANUAL_TOKEN` относятся к совместимому API `/api/reports/send`. Панель и страница `/reports` используют API управления.

Дополнительные свойства и точные defaults находятся в `src/main/resources/application.properties`.
