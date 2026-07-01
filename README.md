# Banking REST API

REST API банковского сервиса на Go.

## Стек

- **Go 1.23+**
- **PostgreSQL 17** с расширением `pgcrypto`
- gorilla/mux, golang-jwt/jwt, logrus, lib/pq

## Быстрый старт

### 1. База данных

```bash
psql -U postgres -c "CREATE DATABASE bankdb;"
psql -U postgres -d bankdb -f migrations/init.sql
```

### 2. Переменные окружения

```bash
export DB_HOST=localhost
export DB_PORT=5432
export DB_USER=postgres
export DB_PASSWORD=postgres
export DB_NAME=bankdb
export JWT_SECRET=your-secret-key
export PGP_KEY=your-pgp-passphrase
export HMAC_SECRET=your-hmac-secret
export SMTP_HOST=smtp.example.com
export SMTP_PORT=587
export SMTP_USER=noreply@example.com
export SMTP_PASS=password
export SERVER_PORT=8080
export LOG_LEVEL=info
```

### 3. Сборка и запуск

```bash
go mod download
go run main.go
```

## Эндпоинты

### Публичные

| Метод | Путь        | Описание              |
|-------|-------------|-----------------------|
| POST  | /register   | Регистрация           |
| POST  | /login      | Аутентификация (JWT)  |

### Защищённые (Bearer JWT)

| Метод | Путь                                 | Описание                     |
|-------|--------------------------------------|------------------------------|
| POST  | /accounts                            | Создать счёт                 |
| GET   | /accounts                            | Список счётов                |
| GET   | /accounts/{id}                       | Получить счёт                |
| POST  | /accounts/{id}/deposit               | Пополнить счёт               |
| POST  | /accounts/{id}/withdraw              | Списать со счёта             |
| GET   | /accounts/{id}/cards                 | Карты счёта                  |
| GET   | /accounts/{id}/predict?days=N        | Прогноз баланса (до 365 дней)|
| POST  | /transfer                            | Перевод между счетами        |
| POST  | /cards                               | Выпустить карту              |
| POST  | /credits                             | Оформить кредит              |
| GET   | /credits                             | Список кредитов              |
| GET   | /credits/{id}/schedule               | График платежей              |
| GET   | /analytics                           | Аналитика (доходы/расходы)   |

## Примеры запросов

### Регистрация

```bash
curl -X POST http://localhost:8080/register \
  -H "Content-Type: application/json" \
  -d '{"username":"ivan","email":"ivan@example.com","password":"secret123"}'
```

### Вход

```bash
curl -X POST http://localhost:8080/login \
  -H "Content-Type: application/json" \
  -d '{"email":"ivan@example.com","password":"secret123"}'
```

### Создание счёта

```bash
curl -X POST http://localhost:8080/accounts \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"currency":"RUB"}'
```

### Перевод

```bash
curl -X POST http://localhost:8080/transfer \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"from_account_id":1,"to_account_id":2,"amount":500}'
```

### Оформление кредита

```bash
curl -X POST http://localhost:8080/credits \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"account_id":1,"principal":100000,"term_months":12}'
```

## Безопасность

- Пароли хешируются через **bcrypt**
- CVV карты хешируется через **bcrypt**
- Номер и срок карты шифруются **AES-256-GCM** (ключ берётся из `PGP_KEY`)
- Целостность номера карты проверяется через **HMAC-SHA256**
- Аутентификация через **JWT HS256**, срок действия токена — 24 часа
- Все запросы к чужим ресурсам возвращают 403

## Шедулер

Каждые 12 часов автоматически обрабатываются просроченные платежи. При недостатке средств начисляется штраф +10%, пользователю отправляется email-уведомление.
