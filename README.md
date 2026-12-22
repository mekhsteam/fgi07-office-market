# ОфисМаркет — магазин для компаний

Интернет-магазин офисных товаров для компаний. Каталог, корзина, личный кабинет с историей заказов и отчётами. Демо-версия MVP: покупатель и менеджер видят разные кабинеты.

Учебный MVP по реальному заказу с FL.ru (заказчик анонимизирован, данные демонстрационные).

## Демо-доступы

| Роль | E-mail | Пароль |
|---|---|---|
| Администратор | admin@office.demo | demo1234 |
| Менеджер | manager@office.demo | demo1234 |
| Покупатель | buyer@office.demo | demo1234 |

## Запуск

```
python server.py            # http://127.0.0.1:8000
PORT=8080 python server.py  # другой порт
```

Зависимости: только стандартная библиотека Python 3.9+ и SQLite. База создаётся автоматически в `data/app.db` и заполняется демо-данными из `config.json`.

## Структура

- `server.py` — HTTP-сервер (stdlib `ThreadingHTTPServer`), REST API, SQLite, проверка ролей и прав на сервере.
- `config.json` — бренд, роли и права, статусы, разделы и стартовые данные.
- `static/` — SPA без сборки: `index.html`, `styles.css`, `app.js`, `logo.svg`.
- `Procfile`, `railway.json`, `requirements.txt` — конфигурация деплоя на Railway.

## Роли

- **Администратор** — права: полный доступ
- **Менеджер** — права: view.all, item.create, item.move, item.edit, item.edit.any, catalog.manage, comment, export
- **Покупатель** — права: comment (может оформлять заказы)

## Скриншоты

![Первый запуск](screenshots/first_run.png)

![Финальная версия](screenshots/final.png)

## Тесты

```
python tests/api_smoke.py   # автономная проверка API: сервер, вход, права, экспорт
```

## Что проверено

- Вход под каждой ролью, разные наборы разделов и прав.
- Сценарные проверки по ТЗ и ограничения прав на API (см. тетрадь FGIp07).
- Адаптивная вёрстка (1440 px и 390 px).

## Где посмотреть

- Демо (Railway, хаб из пяти MVP): https://fgi07-hub-production.up.railway.app/office/
- Зеркало для локальной проверки (Back4App Containers, временная ссылка): https://fgi07trackershub-3mi4wy3b.back4.app/office/
- Исходный код: https://github.com/mekhsteam/fgi07-office-market
- Хаб целиком: https://github.com/mekhsteam/fgi07-trackers-hub

Примечание: домены `*.up.railway.app` в локальной сети автора блокируются провайдером (SNI),
поэтому публичная работоспособность Railway подтверждена внешними узлами check-host.net,
а временное зеркало Back4App открывается локально.
