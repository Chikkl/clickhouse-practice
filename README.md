<document>
# ClickHouse Practical Assignment: Core Concepts Implementation

<document>
# Практическое задание по теме "ClickHouse: Основы"

[![ClickHouse](https://img.shields.io/badge/ClickHouse-2EA043?logo=clickhouse&logoColor=white)](https://clickhouse.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

## 📚 Описание практического задания

Этот репозиторий содержит инфраструктуру для выполнения заданий из курса:  
[**ClickHouse: Основы**](https://stepik.org/course/231939/syllabus?search=7698341583)

### ✅ Обязательные модули
Для аттестации необходимо выполнить **конкретные задания**:
- **Модуль 2.2**: Ввод данных из PostgreSQL
- **Модуль 2.5**: Реализация материализованных представлений
- **Полностью Модуль 3** (кроме 3.3 "Специализированные движки" — эта тема относится к другой аттестации)

> 💡 **Варианты сдачи**:
> 1. Предоставить SQL-скрипты с выполненными заданиями
> 2. Отправить **собранный Docker-образ** с уже выполненными заданиями (предпочтительный вариант)
>    ```bash
>    # После выполнения заданий создайте образ
>    docker commit clickhouse-srv-local ваше_имя/clickhouse-practice:final
>    ```

---

## 🚀 Настройка инфраструктуры

### 1. Подготовка (выполнить один раз)
```powershell
# Создайте необходимые тома Docker
docker volume create clickhouse
docker volume create clickhouse-logs
docker volume create pgdata
docker volume create redisdata
docker volume create storage-minio
```

### 2. Запуск сервисов
```powershell
docker compose -f clickhouse-docker-compose.yml up --build
```

> ⚠️ **Важно**: 
> - Используется кастомный файл композа (`clickhouse-docker-compose.yml`)
> - Флаг `--build` гарантирует применение последних настроек
> - Первый запуск может занять 2-3 минуты (ожидайте полной инициализации сервисов)

---

## 🌐 Список сервисов и подключение

| Сервис | Порт | Учетные данные | Подключение | Админ-панель |
|--------|------|----------------|-------------|--------------|
| **ClickHouse** | 8123 (HTTP)<br>9000 (TCP) | Пользователь: `default`<br>Пароль: `default` | ```clickhouse-client --port 9000 --user default --password default``` | [localhost:8123/play](http://localhost:8123/play) |
| **PostgreSQL** | 5433 | Пользователь: `postgres_user`<br>Пароль: `postgres_password`<br>БД: `postgres_db` | ```psql -h localhost -p 5433 -U postgres_user -d postgres_db``` | — |
| **Redis** | 6380 | Пароль: `redis_password` | ```redis-cli -p 6380 -a redis_password``` | [Redis Commander](http://localhost:8081) (root:root) |
| **Kafka** | 9092 | Без авторизации | Сервер: `localhost:9092` | [Redpanda Console](http://localhost:8080) |
| **MinIO (S3)** | 9001 (интерфейс)<br>9099 (API) | Пользователь: `minioadmin`<br>Пароль: `minioadmin` | Endpoint: `http://localhost:9099` | [localhost:9001](http://localhost:9001) |

---

## 🛠️ Описание компонентов Docker Compose

### 1. ClickHouse
- **Постоянные тома**:
  - Данные: `clickhouse` → `/var/lib/clickhouse`
  - Логи: `clickhouse-logs` → `/var/log/clickhouse-server`
- **Критические настройки**:
  ```yaml
  ulimits:
    nofile:
      soft: 262144
      hard: 262144  # Необходимо для высоконагруженных операций
  ```

### 2. Сервисы для обработки данных
| Сервис | Назначение | Точка интеграции |
|--------|------------|------------------|
| **PostgreSQL** | Источник данных для заданий | Используйте том `pgdata` для сохранения данных |
| **Kafka** | Обработка потоковых данных | Преднастроен для работы с ClickHouse Kafka engine |
| **MinIO** | S3-хранилище | Используется для табличных функций S3 и бэкапов |

### 3. Инструменты мониторинга
- **Redpanda Console**: Мониторинг Kafka-топиков (http://localhost:8080)
- **Redis Commander**: Визуальное управление Redis (http://localhost:8081 — логин: root/root)

---

## 📝 Инструкция по выполнению заданий

### Для Модуля 2.2 (PostgreSQL → ClickHouse)
1. Заполните PostgreSQL тестовыми данными через `postgres_table.sql`
2. Настройте подключение через [движок PostgreSQL](https://clickhouse.com/docs/ru/engines/table-engines/integrations/postgresql)
3. Проверьте синхронизацию данных

### Для Модуля 2.5 (Материализованные представления)
1. Реализуйте материализованное представление в `clickhouse_integration.sql`
2. Настройте [движок Kafka](https://clickhouse.com/docs/ru/engines/table-engines/integrations/kafka) для потоковой обработки
3. Протестируйте преобразование данных в реальном времени

### Для Модуля 3 (Продвинутые операции)
- Используйте MinIO для работы с S3:
  ```sql
  CREATE TABLE s3_table
  ENGINE = S3('http://localhost:9099/data.csv', 'minioadmin', 'minioadmin', 'CSV', ...)
  ```
- Настройте словари с источником из PostgreSQL

---

## 📦 Требования к сдаче задания

### Вариант 1: SQL-скрипты
Добавьте в PR следующие файлы:
```
├── clickhouse_integration.sql    # Основная реализация для ClickHouse
├── postgres_table.sql            # Настройка PostgreSQL
└── kafka_topics_setup.sh         # Опционально: настройка Kafka
```

### Вариант 2: Docker-образ (рекомендуется)
1. Выполните все задания в запущенных контейнерах
2. Зафиксируйте изменения:
   ```bash
   docker commit clickhouse-srv-local ваше_имя/clickhouse-practice:final
   docker commit postgres_container ваше_имя/postgres-practice:final
   ```
3. Загрузите образ в Docker Hub:
   ```bash
   docker push ваше_имя/clickhouse-practice:final
   ```

> 📬 **Для аттестации**: Укажите имя образа в заявке (например, `ваше_имя/clickhouse-practice:final`)

---

## 🔍 Решение проблем

| Проблема | Решение |
|----------|---------|
| `Top-level object must be a mapping` | Никогда не используйте `.sql` файлы с флагом `-f` — только YAML-конфиги |
| Сервисы не подключаются | Дождитесь завершения healthcheck (2-3 минуты) перед тестированием |
| Ошибки прав доступа к томам | Пересоздайте тома через команды `docker volume create` |

---

## 🌟 Полезные советы
1. Используйте клиент ClickHouse внутри контейнера:
   ```bash
   docker exec -it clickhouse-srv-local clickhouse-client --password default
   ```
2. Для автоматической инициализации поместите SQL-файлы в:
   - `/docker-entrypoint-initdb.d/` для ClickHouse
   - `/docker-entrypoint-initdb.d/` для PostgreSQL
3. Просмотр логов в реальном времени:
   ```bash
   docker compose -f clickhouse-docker-compose.yml logs -f clickhouse
   ```

> Эта инфраструктура воспроизводит production-подобные сценарии развертывания ClickHouse, применяемые в реальных аналитических системах.

</document>
<document>

## 📚 Practical Task Overview. English

This repository provides infrastructure for completing practical tasks from the Stepik course:  
[**ClickHouse: Основы (Core Concepts)**](https://stepik.org/course/231939/syllabus?search=7698341583)

### ✅ Required Tasks
Complete **specific modules** to demonstrate core ClickHouse competencies:
- **Module 2.2**: Data ingestion from PostgreSQL
- **Module 2.5**: Materialized views implementation
- **Full Module 3** (except 3.3 "Специализированные движки" - covered in separate certification)

> 💡 **Submission Options**:
> 1. Provide SQL scripts with implemented solutions
> 2. Submit **pre-built Docker image** with all tasks executed (preferred for certification)
>    ```bash
>    # After completing tasks, build and tag your image
>    docker commit clickhouse-srv-local yourname/clickhouse-practice:final
>    ```

---

## 🚀 Infrastructure Setup

### 1. Prerequisites
```powershell
# Create required Docker volumes (execute ONCE)
docker volume create clickhouse
docker volume create clickhouse-logs
docker volume create pgdata
docker volume create redisdata
docker volume create storage-minio
```

### 2. Start Services
```powershell
docker compose -f clickhouse-docker-compose.yml up --build
```

> ⚠️ **Important**: 
> - Uses custom compose file (`clickhouse-docker-compose.yml`)
> - `--build` ensures latest configurations are applied
> - First launch may take 2-3 minutes for all services to initialize

---

## 🌐 Service Overview

| Service | Port | Credentials | Connection Details | Admin UI |
|---------|------|-------------|-------------------|----------|
| **ClickHouse** | 8123 (HTTP)<br>9000 (TCP) | User: `default`<br>Password: `default` | ```clickhouse-client --port 9000 --user default --password default``` | [localhost:8123/play](http://localhost:8123/play) |
| **PostgreSQL** | 5433 | User: `postgres_user`<br>Password: `postgres_password`<br>DB: `postgres_db` | ```psql -h localhost -p 5433 -U postgres_user -d postgres_db``` | - |
| **Redis** | 6380 | Password: `redis_password` | ```redis-cli -p 6380 -a redis_password``` | [Redis Commander](http://localhost:8081) (root:root) |
| **Kafka** | 9092 | No auth | Bootstrap server: `localhost:9092` | [Redpanda Console](http://localhost:8080) |
| **MinIO (S3)** | 9001 (console)<br>9099 (API) | User: `minioadmin`<br>Password: `minioadmin` | Endpoint: `http://localhost:9099` | [localhost:9001](http://localhost:9001) |

---

## 🛠️ Key Components Explanation

### 1. ClickHouse Configuration
- **Persistent storage**: 
  - Data: `clickhouse` volume → `/var/lib/clickhouse`
  - Logs: `clickhouse-logs` volume → `/var/log/clickhouse-server`
- **Critical settings**:
  ```yaml
  ulimits:
    nofile:
      soft: 262144
      hard: 262144  # Required for high-performance operations
  ```

### 2. Data Pipeline Services
| Service | Purpose | Integration Point |
|---------|---------|-------------------|
| **PostgreSQL** | Source database for data ingestion tasks | Use `pgdata` volume for persistent storage |
| **Kafka** | Stream processing pipeline | Pre-configured for ClickHouse Kafka engine |
| **MinIO** | S3-compatible storage | Required for S3 table functions and backups |

### 3. Monitoring Tools
- **Redpanda Console**: Kafka topics monitoring (http://localhost:8080)
- **Redis Commander**: Visual Redis management (http://localhost:8081 - login: root/root)

---

## 📝 Practical Task Implementation Guide

### For Module 2.2 (PostgreSQL → ClickHouse)
1. Populate PostgreSQL with test data using `postgres_table.sql`
2. Create [PostgreSQL table engine](https://clickhouse.com/docs/en/engines/table-engines/integrations/postgresql) connection
3. Verify data synchronization

### For Module 2.5 (Materialized Views)
1. Implement materialized view in `clickhouse_integration.sql`
2. Configure [Kafka engine](https://clickhouse.com/docs/en/engines/table-engines/integrations/kafka) for streaming
3. Test real-time data transformation

### For Module 3 (Advanced Operations)
- Use MinIO for S3-based operations:
  ```sql
  CREATE TABLE s3_table
  ENGINE = S3('http://localhost:9099/data.csv', 'minioadmin', 'minioadmin', 'CSV', ...)
  ```
- Implement dictionary sources from PostgreSQL

---

## 📦 Submission Requirements

### Option 1: SQL Scripts Submission
Include these files in your PR:
```
├── clickhouse_integration.sql    # Main ClickHouse implementation
├── postgres_table.sql            # PostgreSQL setup
└── kafka_topics_setup.sh         # Optional: Kafka configuration
```

### Option 2: Docker Image (Recommended)
1. Complete all tasks in running containers
2. Commit final state:
   ```bash
   docker commit clickhouse-srv-local yourname/clickhouse-practice:final
   docker commit postgres_container yourname/postgres-practice:final
   ```
3. Push to Docker Hub:
   ```bash
   docker push yourname/clickhouse-practice:final
   ```

> 📬 **Certification Note**: Provide image name in your submission (e.g., `yourname/clickhouse-practice:final`)

---

## 🔍 Troubleshooting

| Issue | Solution |
|-------|----------|
| `Top-level object must be a mapping` | Never use `.sql` files with `-f` flag - only YAML compose files |
| Services not connecting | Wait 2-3 minutes for health checks to complete before testing |
| Volume permission errors | Recreate volumes using the provided `docker volume create` commands |

---

## 🌟 Pro Tips
1. Use `clickhouse-client` inside container for direct access:
   ```bash
   docker exec -it clickhouse-srv-local clickhouse-client --password default
   ```
2. Initialize data automatically by placing SQL files in:
   - `/docker-entrypoint-initdb.d/` for ClickHouse
   - `/docker-entrypoint-initdb.d/` for PostgreSQL
3. Monitor logs with:
   ```bash
   docker compose -f clickhouse-docker-compose.yml logs -f clickhouse
   ```
