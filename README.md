# Архитектурные решения (ADR) — Интернет-магазин

> **[Просмотр диаграмм (C4, ER, Sequence, Deployment)](DIAGRAMS.md)**

## 1. Технологический стек

| Компонент | Технология | Обоснование |
|---|---|---|
| Backend | PHP 8.3 / Symfony 7 | Зрелый фреймворк, Symfony Security, Doctrine ORM, Messenger, Validator |
| API Layer | API Platform / FOSRestBundle | OpenAPI auto-generation, сериализация, пагинация |
| База данных | PostgreSQL 16 | JSONB для снапшотов, pgcrypto для шифрования PII, full-text search |
| Кеш / Сессии | Redis 7 | In-memory кеш, session storage, rate limit counters, Messenger transport |
| Очередь | Symfony Messenger + Redis transport | Асинхронные задачи без внешнего брокера |
| Frontend | React / TypeScript (SPA) | Отдельные SPA для покупателя и админки |
| Reverse Proxy | Nginx | TLS, rate limiting, security headers, static serving |
| Object Storage | S3-compatible (MinIO / AWS S3) | Изображения товаров, GDPR-экспорты |
| CDN | CloudFlare | Кеш статики, WAF, DDoS protection |

---

## 2. Безопасность

### 2.1 Аутентификация

| Аспект | Решение |
|---|---|
| Хеширование паролей | `password_hash()` с `PASSWORD_ARGON2ID` (Symfony PasswordHasher) |
| JWT | RS256 (асимметричные ключи), access_token TTL 15 мин, `lexik/jwt-authentication-bundle` |
| Refresh tokens | Opaque token, хранится хешированным в БД, ротация при каждом использовании |
| Обнаружение кражи | При повторном использовании отозванного refresh_token — отзыв ВСЕХ токенов пользователя |
| OAuth 2.0 | Authorization Code Flow + PKCE (S256), state parameter (CSRF), `knpuniversity/oauth2-client-bundle` |
| CAPTCHA | reCAPTCHA v3 / hCaptcha на registration, login, forgot-password |

### 2.2 Авторизация

| Аспект | Решение |
|---|---|
| RBAC | Роли: `customer`, `admin`, `super_admin`. Symfony Security Voters |
| Resource ownership | Пользователь видит только свои заказы, адреса, карты. Проверка `user_id` в каждом запросе |
| Admin endpoints | Отдельный firewall `/admin/*`, требует роль `ROLE_ADMIN` |
| Rate limiting | Nginx + Redis: 100 req/min public, 60 req/min auth, 30 req/min admin. Brute-force lock: 5 попыток → 15 мин |

### 2.3 Защита данных

| Угроза | Контрмера |
|---|---|
| SQL Injection | Doctrine ORM (prepared statements), Symfony ParamConverter |
| XSS | React auto-escaping, Content-Security-Policy header, HttpOnly cookies |
| CSRF | SameSite=Strict cookies, state parameter в OAuth, JWT в Authorization header (не cookie) |
| CORS | Whitelist доменов в Nginx, NelmioCorsBundle |
| Clickjacking | X-Frame-Options: DENY, CSP frame-ancestors: none |
| Data exposure | Пароли никогда не возвращаются в API. Карты — только last4/brand/expiry |
| File upload | Валидация MIME-type, размер <5MB, конвертация в webp, antivirus scan |

### 2.4 PCI DSS (упрощённый)

- Полный номер карты **никогда** не сохраняется на нашей стороне
- Хранится только `gateway_token` (токен платёжного шлюза), зашифрованный AES-256-GCM
- Ключи шифрования — в переменных окружения (Vault в production)

---

## 3. Масштабирование

### 3.1 Горизонтальное масштабирование

```
                    ┌─────────────┐
                    │  CloudFlare │  CDN + WAF + DDoS
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │     LB      │  Load Balancer (L7)
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
        ┌─────▼─────┐┌────▼─────┐┌─────▼─────┐
        │ PHP-FPM 1 ││ PHP-FPM 2││ PHP-FPM 3 │  Stateless (JWT)
        └─────┬─────┘└────┬─────┘└─────┬─────┘
              │            │            │
              └────────────┼────────────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
        ┌─────▼─────┐┌────▼─────┐┌─────▼─────┐
        │ PG Primary ││ PG Replica││   Redis   │
        │  (write)   ││  (read)   ││ (cluster) │
        └───────────┘└───────────┘└───────────┘
```

- **Stateless API**: JWT-токены, нет серверных сессий (кроме OAuth flow — Redis TTL 10 мин)
- **PHP-FPM pods**: Горизонтальное масштабирование через HPA (CPU/memory triggers)
- **Messenger workers**: Отдельные поды, масштабируются по длине очереди
- **БД read replicas**: Doctrine read/write connection split. SELECT → replica, INSERT/UPDATE → primary

### 3.2 Узкие места и решения

| Узкое место | Решение |
|---|---|
| Каталог (read-heavy) | Redis кеш (TTL 5 мин), HTTP Cache-Control headers, CDN |
| Оформление заказа (write contention) | `SELECT ... FOR UPDATE` на cart_items + products, оптимистичный retry |
| Загрузка изображений | Async optimization (Messenger worker), S3 + CDN |
| Email рассылка | Async через Messenger, отдельный worker pool |
| Статистика | Materialized views / pre-computed aggregates, Redis кеш (TTL 5 мин) |
| Audit log (append-heavy) | Партиционирование по `created_at` (monthly), отдельный tablespace |

---

## 4. Кеширование

### 4.1 Стратегия кеширования (многоуровневая)

```
Browser Cache (Cache-Control)
    └─→ CDN Cache (CloudFlare)
         └─→ Application Cache (Redis)
              └─→ Database (PostgreSQL)
```

### 4.2 Политики кеширования по ресурсам

| Ресурс | TTL | Стратегия | Инвалидация |
|---|---|---|---|
| Список категорий | 5 мин | Redis + HTTP `public, max-age=300` | При CRUD категории (admin) |
| Список товаров (страница) | 1 мин | Redis `cache:products:{hash}` | При CRUD товара (admin) |
| Карточка товара | 5 мин | Redis `cache:product:{id}` | При UPDATE товара |
| Корзина | Без кеша | — | Мутации частые, данные персональные |
| Заказы пользователя | Без кеша | — | Персональные данные |
| Статистика (admin) | 5 мин | Redis `cache:admin:dashboard` | TTL-based, Messenger recalc |
| Статика (JS/CSS/img) | 1 год | CDN + immutable + versioned filename | Deploy = new hash |

### 4.3 Инвалидация

- **Tag-based**: Redis tags (`products`, `categories`). При изменении товара — `DEL cache:product:{id}` + `DEL cache:products:*`
- **Event-driven**: Doctrine EventListener при `postUpdate`/`postRemove` → dispatch cache invalidation
- **TTL-based fallback**: Все ключи имеют TTL, даже при пропуске инвалидации данные обновятся

---

## 5. GDPR Compliance

### 5.1 Принципы

| Принцип GDPR | Реализация |
|---|---|
| **Lawfulness** | Явное согласие при регистрации (`gdpr_consent`), granular consents |
| **Purpose limitation** | Данные используются только для: выполнение заказов, коммуникация, аналитика (с согласия) |
| **Data minimization** | Собираем минимум: email, name, phone (опционально), адреса доставки |
| **Storage limitation** | Soft delete + обезличивание по запросу. Аудит-лог — 3 года (юридическое требование) |
| **Integrity & confidentiality** | PII зашифрованы (pgcrypto), TLS everywhere, access logging |
| **Accountability** | Audit log всех действий с PII, GDPR consent log с IP и User-Agent |

### 5.2 Права субъекта данных

| Право | Эндпоинт | Реализация |
|---|---|---|
| Right to Access | `GET /gdpr/consents` | Просмотр текущих согласий |
| Right to Portability | `POST /gdpr/export` | Async export в JSON: profile, orders, addresses, payments (без sensitive) |
| Right to Erasure | `POST /gdpr/delete` | Soft delete + обезличивание PII. Заказы сохраняются (бухучёт) с `user: "Удалённый"` |
| Right to Rectification | `PATCH /users/me` | Редактирование профиля |
| Right to Restrict | `PUT /gdpr/consents` | Отзыв согласия на маркетинг / аналитику |

### 5.3 Обезличивание при удалении

```
Было:                          Стало:
email: ivan@mail.ru            email: deleted_a1b2c3@anonymized.local
name: Иван Иванов              name: Удалённый пользователь
phone: +7 999 123-45-67        phone: NULL
addresses: [...]               addresses: [] (удалены)
saved_cards: [...]             saved_cards: [] (удалены)
orders: [{user_id: abc}]       orders: [{user_id: abc}] (сохранены для бухучёта)
                               deleted_at: 2026-04-08T...
                               is_active: false
```

### 5.4 Cookie Policy

- **Strictly necessary** (sessions): Без согласия
- **Analytics** (cookie_analytics consent): Только с явного согласия
- **Marketing**: Только с явного согласия
- Cookie banner на фронтенде с гранулярным выбором

---

## 6. Обработка ошибок и устойчивость

### 6.1 Отказоустойчивость

| Компонент | Стратегия |
|---|---|
| Redis недоступен | Graceful degradation: запросы идут напрямую в БД, кеш пропускается |
| PostgreSQL replica down | Все запросы переключаются на primary (Doctrine fallback) |
| Payment gateway timeout | Retry с exponential backoff (3 попытки), статус `pending`, webhook для подтверждения |
| Email service down | Messenger retry policy: 3 attempts, delays [1s, 60s, 300s], dead letter queue |
| Messenger worker crash | Supervisor auto-restart, unacked messages redelivered |

### 6.2 Идемпотентность

- `POST /payments` — idempotency key (header `Idempotency-Key: {uuid}`). Повторный запрос с тем же ключом возвращает кешированный результат.
- `POST /orders` — проверка: если корзина пуста (уже создан заказ) → 400, а не дубль.

---

## 7. Мониторинг и логирование

| Аспект | Инструмент |
|---|---|
| Application logs | Monolog → stdout (structured JSON) → ELK / Loki |
| Metrics | Prometheus + Grafana (PHP-FPM metrics, Redis, PostgreSQL) |
| Error tracking | Sentry (PHP SDK, `sentry/sentry-symfony`) |
| Audit trail | `audit_log` таблица (append-only, партиционирование) |
| Uptime | Health check endpoint `GET /health` (DB, Redis, Messenger connectivity) |

---

## 8. Диаграмма переходов статусов заказа

```
                    ┌─────────┐
                    │ pending │ ← Создан из корзины
                    └────┬────┘
                         │ POST /payments (успех)
                    ┌────▼────┐
             ┌──────│  paid   │──────┐
             │      └────┬────┘      │
             │           │ admin     │ admin: cancel
             │      ┌────▼──────┐   │
             │      │processing │   │
             │      └────┬──────┘   │
             │           │ admin    │
             │      ┌────▼────┐    │
             │      │ shipped │    │
             │      └────┬────┘    │
             │           │ admin   │
             │      ┌────▼─────┐   │
             │      │delivered │   │
             │      └────┬─────┘   │
             │           │ customer│
             │  ┌────────▼────────┐│
             │  │return_requested ││
             │  └───┬─────────┬───┘│
             │      │approved │rejected
             │ ┌────▼───┐     │    │
             │ │returned│     │    │
             │ └────────┘     │    │
             │           ┌────▼────▼┐
              └──────────►│cancelled │
                          └──────────┘
```

---

## 9. Полнотекстовый поиск (MeiliSearch vs Elasticsearch)

### 9.1 Контекст

Каталог товаров требует полнотекстового поиска с автодополнением, фасетной фильтрацией (категория, цвет, размер, бренд, диапазон цен), подсветкой результатов и толерантностью к опечаткам. PostgreSQL `tsvector` не покрывает все требования (нет фасетов, слабое автодополнение, нет встроенного typo-tolerance).

### 9.2 Рассмотренные альтернативы

| Критерий | MeiliSearch | Elasticsearch | PostgreSQL FTS |
|---|---|---|---|
| Latency (p99) | <50 ms | <100 ms | <200 ms |
| Typo-tolerance | Встроенная (Levenshtein) | Требует настройки fuzzy | Нет |
| Фасетная фильтрация | Встроенная | Встроенная (aggregations) | Ручная (сложные JOIN) |
| Автодополнение | Встроенное | Completion suggester | Нет |
| Потребление ресурсов | ~128 MB RAM | ~2-4 GB RAM | 0 (встроен) |
| Сложность настройки | Минимальная | Высокая (tuning, mappings) | Минимальная |
| Масштабирование | Single-node (до ~10M docs) | Кластер (шардирование) | Зависит от БД |
| PHP SDK | meilisearch/meilisearch-php | elasticsearch/elasticsearch | Doctrine native |

### 9.3 Решение

**MeiliSearch** — как основной поисковый движок.

### 9.4 Обоснование

- **Достаточная производительность**: Для каталога <1M товаров MeiliSearch обеспечивает <50ms latency при минимальном потреблении ресурсов
- **Typo-tolerance из коробки**: Критично для e-commerce (пользователи часто допускают опечатки в поисковой строке)
- **Простота интеграции**: REST API, официальный PHP SDK, минимальная конфигурация
- **Фасеты без дополнительной настройки**: `filterableAttributes` + `facets` в запросе
- **Стоимость**: MeiliSearch требует ~128 MB RAM vs 2-4 GB для Elasticsearch
- **Elasticsearch избыточен** для текущего масштаба (<1M товаров); миграция возможна при росте >5M документов

### 9.5 Стратегия индексации

```
Doctrine Entity → PostPersist/PostUpdate/PostRemove Event
    → Symfony Messenger (async)
        → MeiliSearch Indexer Worker
            → MeiliSearch REST API (addDocuments / deleteDocument)
```

- **Асинхронная индексация** через Symfony Messenger (Redis transport) — не блокирует ответ API
- **Batch reindex**: Команда `bin/console app:search:reindex` для полной переиндексации
- **Индексируемые поля**: name, description, category, brand, color, size, price, avg_rating
- **Filterable**: category, brand, color, size, price, rating
- **Sortable**: price, rating, created_at

### 9.6 Fallback

При недоступности MeiliSearch — деградация до PostgreSQL ILIKE с ограниченной функциональностью (без фасетов и typo-tolerance). Мониторинг через health check.

---

## 10. Стратегия версионирования API

### 10.1 Контекст

API должен поддерживать обратную совместимость при эволюции. Необходима стратегия, которая не ломает существующих клиентов при добавлении новых возможностей.

### 10.2 Рассмотренные альтернативы

| Подход | Преимущества | Недостатки |
|---|---|---|
| URL prefix (`/api/v1/`) | Явный, понятный, легко маршрутизировать | Дублирование кода при мажорной версии |
| Header (`Accept: application/vnd.eshop.v1+json`) | Чистые URL | Сложнее тестировать, менее очевидно |
| Query param (`?version=1`) | Простой | Кешируется хуже, менее RESTful |

### 10.3 Решение

**URL prefix versioning** — `/api/v1/`, `/api/v2/` (при необходимости).

### 10.4 Обоснование

- **Однозначность**: Клиент явно указывает версию в URL — нет ambiguity
- **Маршрутизация**: Nginx/Symfony routing легко направляет трафик на нужный контроллер
- **Кеширование**: CDN может кешировать `/v1/` и `/v2/` независимо
- **Прозрачность**: Документация OpenAPI для каждой версии — отдельная спецификация

### 10.5 Правила обратной совместимости

| Изменение | Совместимость | Требует новую версию? |
|---|---|---|
| Добавление нового endpoint | Backward compatible | Нет |
| Добавление optional поля в response | Backward compatible | Нет |
| Добавление optional поля в request | Backward compatible | Нет |
| Удаление поля из response | **Breaking** | Да (v2) |
| Изменение типа поля | **Breaking** | Да (v2) |
| Добавление required поля в request | **Breaking** | Да (v2) |
| Изменение enum values | **Breaking** | Да (v2) |

### 10.6 Lifecycle

- **v1**: Текущая (active). Все новые фичи добавляются сюда (обратно совместимо)
- При первом breaking change → создаётся **v2**
- **Deprecation policy**: v(N-1) поддерживается минимум 6 месяцев после релиза v(N)
- Deprecated endpoint возвращает header `Sunset: <date>` и `Deprecation: true`

---

## 11. Стратегия тестирования

### 11.1 Пирамида тестирования

```
        ╱╲
       ╱E2E╲         ~10 сценариев (критический путь)
      ╱──────╲
     ╱Integration╲   ~100 тестов (API endpoints, DB)
    ╱──────────────╲
   ╱  Unit Tests    ╲ ~500 тестов (domain logic, services)
  ╱──────────────────╲
```

### 11.2 Уровни тестирования

| Уровень | Инструмент | Покрытие | Скорость |
|---|---|---|---|
| **Unit** | PHPUnit 11 | Domain entities, Value Objects, Services, Validators | <30 сек |
| **Integration** | PHPUnit + Symfony WebTestCase | API endpoints, Doctrine repositories, Messenger handlers | <3 мин |
| **E2E** | PHPUnit + API client | Полные сценарии (регистрация → заказ → оплата → возврат) | <5 мин |
| **Static analysis** | PHPStan level 8 + Psalm | Type safety, dead code, deprecated usage | <1 мин |
| **Code style** | PHP CS Fixer (PSR-12 + Symfony) | Консистентность кода | <30 сек |
| **Security** | Symfony Security Checker + Snyk | Уязвимости в зависимостях | <1 мин |

### 11.3 Что тестируем на каждом уровне

**Unit тесты:**
- Domain logic: расчёт скидок, валидация промо-кодов, переходы статусов заказа
- Value Objects: Money, Email, SKU
- Event-driven logic: обработка Domain Events
- Guard clauses: граничные условия, edge cases

**Integration тесты:**
- API endpoints: request → response (status code, body, headers)
- Аутентификация / авторизация: JWT, RBAC, resource ownership
- Database: Doctrine repositories (fixtures + assertions)
- Messenger: отправка и обработка сообщений

**E2E тесты (критический путь):**
1. Регистрация → верификация email → логин
2. OAuth логин → привязка аккаунта
3. Поиск → добавление в корзину → применение купона → оформление заказа → оплата
4. Гостевая корзина → регистрация → merge → заказ
5. Заказ → запрос возврата → одобрение → возврат средств
6. Админ: CRUD товара с вариантами → модерация отзыва
7. GDPR: экспорт данных → удаление аккаунта
8. 2FA: настройка → логин с 2FA → отключение
9. Webhook: асинхронное подтверждение платежа
10. Админ: блокировка пользователя → невозможность логина

### 11.4 Test Database

- Отдельная PostgreSQL база `eshop_test`
- Миграции применяются перед тестами (`doctrine:schema:create`)
- Каждый тест в транзакции с rollback (DAMADoctrineTestBundle)
- Фикстуры: `doctrine/doctrine-fixtures-bundle` + `zenstruck/foundry`

### 11.5 Целевое покрытие

| Метрика | Цель |
|---|---|
| Line coverage | ≥80% |
| Branch coverage | ≥70% |
| Mutation score (Infection) | ≥60% |
| Критический путь | 100% E2E |

---

## 12. CI/CD Pipeline

### 12.1 Контекст

Нужен автоматизированный pipeline для сборки, тестирования, анализа и деплоя. Выбор — GitHub Actions (интеграция с репозиторием, бесплатные minutes для open-source).

### 12.2 Pipeline

```
┌──────────────────────────────────────────────────────────────────────┐
│                        GitHub Actions CI/CD                          │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌─────────┐   ┌───────────┐   ┌───────────┐   ┌──────────────────┐ │
│  │  Lint   │──▶│   Test    │──▶│  Build    │──▶│ Deploy (staging) │ │
│  └─────────┘   └───────────┘   └───────────┘   └───────┬──────────┘ │
│                                                         │            │
│                                              (manual approval)       │
│                                                         │            │
│                                                ┌────────▼─────────┐  │
│                                                │Deploy (production)│  │
│                                                └──────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

### 12.3 Этапы (stages)

| Stage | Шаги | Триггер |
|---|---|---|
| **Lint** | PHP CS Fixer (dry-run), PHPStan level 8, Psalm, OpenAPI lint | Каждый push, каждый PR |
| **Test** | PHPUnit (unit + integration), Infection (mutation testing) | Каждый push, каждый PR |
| **Security** | `composer audit`, Snyk container scan, Trivy image scan | Каждый push + ежедневно по расписанию |
| **Build** | Docker build (multi-stage), push to Container Registry | Merge в `main` |
| **Deploy staging** | Helm upgrade → Kubernetes staging namespace | Автоматически после Build |
| **Deploy production** | Helm upgrade → Kubernetes production namespace | Manual approval (GitHub Environment) |

### 12.4 Services в CI

```yaml
services:
  postgres:
    image: postgres:16-alpine
    env:
      POSTGRES_DB: eshop_test
      POSTGRES_USER: test
      POSTGRES_PASSWORD: test
  redis:
    image: redis:7-alpine
  meilisearch:
    image: getmeili/meilisearch:v1.6
    env:
      MEILI_NO_ANALYTICS: true
```

### 12.5 Docker (multi-stage)

```
FROM php:8.3-fpm-alpine AS base
  → composer install (--no-dev for production)
  → PHP extensions: pdo_pgsql, redis, intl, zip, gd

FROM base AS test
  → composer install (with dev)
  → PHPUnit, PHPStan, Infection

FROM base AS production
  → OPcache enabled, preloading
  → Non-root user
  → Health check: php-fpm ping
```

### 12.6 Стратегия деплоя

| Аспект | Решение |
|---|---|
| Стратегия | **Rolling update** (Kubernetes), maxSurge=1, maxUnavailable=0 |
| Миграции | `doctrine:migrations:migrate --no-interaction` в init container |
| Rollback | `helm rollback` на предыдущий revision |
| Health checks | Liveness: `/health` (PHP-FPM ping), Readiness: `/health` (DB + Redis connectivity) |
| Secrets | Kubernetes Secrets (mounted as env vars), HashiCorp Vault в production |
| Feature flags | Symfony config parameters + env vars, без внешнего сервиса |

---

## 13. Domain Events и Event Bus

### 13.1 Контекст

Система имеет множество побочных эффектов: при создании заказа нужно списать остатки, отправить email, обновить статистику; при одобрении отзыва — пересчитать рейтинг и обновить поисковый индекс. Прямые вызовы между сервисами создают жёсткое сцепление.

### 13.2 Рассмотренные альтернативы

| Подход | Преимущества | Недостатки |
|---|---|---|
| Прямые вызовы сервисов | Простота, трассировка | Жёсткое сцепление, сложно добавлять подписчиков |
| Symfony EventDispatcher (sync) | Встроенный, нет latency | Блокирует ответ, одна ошибка ломает всё |
| Symfony Messenger (async) | Async, retry, dead letter | Eventual consistency, сложнее дебаг |
| Внешний broker (RabbitMQ/Kafka) | Production-grade, persistence | Overkill для текущего масштаба |

### 13.3 Решение

**Двухуровневый подход:**
1. **Domain Events** — синхронные (Symfony EventDispatcher) для критичной бизнес-логики в рамках транзакции
2. **Async Messages** — асинхронные (Symfony Messenger + Redis transport) для побочных эффектов

### 13.4 Обоснование

- **Синхронные Domain Events** гарантируют транзакционную целостность (всё в одном DB transaction): списание остатков при создании заказа, проверка лимитов купона
- **Асинхронные Messages** не блокируют ответ API и допускают eventual consistency: отправка email, обновление поискового индекса, пересчёт рейтинга, генерация PDF
- **Retry + Dead Letter**: при ошибке обработчика — 3 попытки с экспоненциальной задержкой, затем dead letter queue для ручного разбора
- **Не нужен внешний broker**: Redis transport через Symfony Messenger покрывает потребности для <1000 msg/sec. При росте — миграция на RabbitMQ без изменения кода (только конфиг transport)

### 13.5 Карта Domain Events

| Event | Источник | Sync подписчики | Async подписчики |
|---|---|---|---|
| `OrderCreated` | OrderService | Списание остатков, Фиксация цен | Email, Notification, Статистика |
| `OrderStatusChanged` | AdminOrderService | — | Email, Notification, Webhook (для shipped) |
| `PaymentCompleted` | PaymentService / Webhook | Обновить статус заказа (→ paid) | Email (чек), Генерация инвойса PDF |
| `RefundApproved` | AdminRefundService | Возврат средств через gateway, Восстановление остатков | Email, Notification |
| `ReviewCreated` | ReviewService | — | Notification (админу), Модерация queue |
| `ReviewApproved` | AdminReviewService | — | Пересчёт avg_rating, Обновление MeiliSearch индекса |
| `UserRegistered` | AuthService | — | Email верификации, Welcome notification |
| `UserBlocked` | AdminUserService | Отзыв всех refresh_token | Notification (пользователю) |
| `ProductUpdated` | AdminProductService | Инвалидация кеша Redis | Обновление MeiliSearch индекса |
| `CouponApplied` | CartService | Проверка лимитов, Расчёт скидки | — |

### 13.6 Messenger Transport Configuration

```yaml
# config/packages/messenger.yaml
framework:
    messenger:
        transports:
            async:
                dsn: 'redis://redis:6379/messages'
                retry_strategy:
                    max_retries: 3
                    delay: 1000        # 1 сек
                    multiplier: 5      # 1s → 5s → 25s
                    max_delay: 60000   # макс 60 сек
            failed:
                dsn: 'redis://redis:6379/messages_failed'

        routing:
            'App\Message\SendEmailMessage': async
            'App\Message\UpdateSearchIndexMessage': async
            'App\Message\RecalculateRatingMessage': async
            'App\Message\GenerateInvoicePdfMessage': async
            'App\Message\SendNotificationMessage': async
            'App\Message\ExportUserDataMessage': async
            'App\Message\AnonymizeUserDataMessage': async
```

### 13.7 Мониторинг

- **Queue depth**: Prometheus metric `messenger_messages_waiting` → alert при >1000
- **Failed messages**: `messenger_messages_failed` → alert при >0
- **Processing time**: historgram per message type
- **Dead letter**: `bin/console messenger:failed:show` — ежедневный review
