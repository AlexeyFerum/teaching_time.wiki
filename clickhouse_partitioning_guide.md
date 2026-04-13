# Партиционирование в ClickHouse: Базовое руководство

---

## Содержание

1. [Что такое партиционирование и зачем оно нужно](#1-что-такое-партиционирование-и-зачем-оно-нужно)
2. [Как работает партиционирование в ClickHouse](#2-как-работает-партиционирование-в-clickhouse)
3. [Синтаксис PARTITION BY](#3-синтаксис-partition-by)
4. [Стратегии партиционирования](#4-стратегии-партиционирования)
5. [Управление партициями: DDL-команды](#5-управление-партициями-ddl-команды)
6. [Системные таблицы для мониторинга](#6-системные-таблицы-для-мониторинга)
7. [Оптимизация запросов с помощью партиций](#7-оптимизация-запросов-с-помощью-партиций)
8. [TTL и автоматическое удаление партиций](#8-ttl-и-автоматическое-удаление-партиций)
9. [Репликация и партиции](#9-репликация-и-партиции)
10. [Практические примеры и антипаттерны](#10-практические-примеры-и-антипаттерны)

---

## 1. Что такое партиционирование и зачем оно нужно

**Партиционирование** — это разбиение данных таблицы на логические части (партиции) по значению одного или нескольких столбцов. Каждая партиция хранится в отдельном наборе файлов на диске.

### Зачем использовать партиционирование

- **Ускорение удаления данных** — `DROP PARTITION` происходит мгновенно, без сканирования строк.
- **Pruning партиций** — ClickHouse автоматически пропускает партиции, не подходящие под условие `WHERE`.
- **Управление жизненным циклом данных (TTL)** — устаревшие партиции удаляются или переносятся целиком.
- **Перенос данных между дисками** — партиции можно перемещать между дисковыми томами.
- **Параллелизм фоновых слияний** — слияния (merges) происходят внутри одной партиции.

> ⚠️ **Важно:** Партиционирование в ClickHouse — это **не** замена первичному ключу (ORDER BY). Оно работает совместно с ним.

---

## 2. Как работает партиционирование в ClickHouse

### Физическая структура

При вставке данных ClickHouse создаёт **parts** (конечные неизменяемые директории, в которых хранятся куски данных) - для движков семейства MergeTree. Один инсерт генерирует одну или несколько part (поэтому не стоит мучать ClickHouse частыми маленькими вставками). Каждый part принадлежит одной партиции. Имя директории part включает имя партиции(если исходная MergeTree таблица партиционирована) или просто "all" (как дефолтная партиция):

```text
/var/lib/clickhouse/data/<database>/<table>/
    ├── 20240101_1_1_0/       # партиция 20240101, part 1
    ├── 20240101_2_2_0/       # партиция 20240101, part 2
    ├── 20240102_3_3_0/       # партиция 20240102, part 1
    └── 20240103_4_4_0/       # партиция 20240103, part 1
```

### Жизненный цикл part

1. **INSERT** → создаётся новый part в нужной партиции.
2. **Background merge** → мелкие parts внутри одной партиции сливаются в крупные.
3. **DROP/DETACH PARTITION** → все parts партиции удаляются/отключаются атомарно. Не забываем, что есть еще много [операций](https://clickhouse.com/docs/sql-reference/statements/alter/partition), которые мы можем проводить с партами и партициями. 


## 3. Синтаксис PARTITION BY

### Базовый синтаксис

```sql
CREATE TABLE table_name
(
    column1 DataType,
    column2 DataType,
    ...
)
ENGINE = MergeTree()
PARTITION BY <выражение>
ORDER BY <столбцы>
[SETTINGS ...]
```

### Примеры выражений PARTITION BY

```sql
-- По году
PARTITION BY toYear(event_date)

-- По году и месяцу (наиболее популярный вариант)
PARTITION BY toYYYYMM(event_date)

-- По году, месяцу и дню (для высоконагруженных таблиц)
PARTITION BY toYYYYMMDD(event_date)

-- По кварталу
PARTITION BY (toYear(event_date), toQuarter(event_date))

-- По строковому полю (категории)
PARTITION BY category

-- По диапазону числового значения (intDiv делит на бакеты)
PARTITION BY intDiv(user_id, 1000000)

-- По нескольким полям (создаёт составную партицию)
PARTITION BY (toYYYYMM(event_date), region)

-- Без партиционирования (одна партиция 'all')
-- PARTITION BY не указывается или:
PARTITION BY tuple()
```

Самый релевантный вариант, в том числе, исходя из [документации ClickHouse](https://clickhouse.com/docs/engines/table-engines/mergetree-family/custom-partitioning-key) - партиционирование по месяцу. Не забываем, что партиции должны содержать примерно одинаковые объемы данных. 

---

## 4. Стратегии партиционирования

### 4.1 Партиционирование по дате (рекомендуется)

Самая распространённая стратегия для событийных и временных данных.

```sql
CREATE TABLE events
(
    event_id    UInt64,
    event_date  Date,
    user_id     UInt64,
    event_type  String,
    payload     String
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(event_date)
ORDER BY (event_type, user_id, event_date)
SETTINGS index_granularity = 8192;
```

**Когда использовать:**
- Данные имеют чёткую временную структуру.
- Часто нужно удалять старые данные (например, старше N месяцев).
- Большинство запросов фильтрует по диапазону дат.

### 4.2 Партиционирование по месяцам с хранением нескольких лет

```sql
CREATE TABLE user_activity
(
    dt          DateTime,
    user_id     UInt64,
    action      LowCardinality(String),
    duration_ms UInt32
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(dt)
ORDER BY (user_id, dt)
TTL dt + INTERVAL 2 YEAR DELETE
SETTINGS index_granularity = 8192;
```

### 4.3 Партиционирование по дням (высокий трафик)

Имеет смысл, если в рамках одного дня накапливаются большие объемы данных И вы также выбираете информацию за несколько дней (но не за весь месяц). 

```sql
CREATE TABLE access_logs
(
    log_date    Date,
    server_id   UInt16,
    status_code UInt16,
    url         String,
    response_ms UInt32
)
ENGINE = MergeTree()
PARTITION BY toYYYYMMDD(log_date)
ORDER BY (server_id, log_date, status_code)
SETTINGS index_granularity = 8192;
```

> ⚠️ **Осторожно:** Слишком мелкие партиции (например, по часам) создают тысячи parts(потому что слияние становится ограниченным - нельзя делать merge part между разными партициями) и замедляют работу. Рекомендуется не более 1000–2000 активных партиций на таблицу. ПОЖАЛУЙСТА, грамотно выбирайте ключ партиционирования.

### 4.4 Партиционирование по категориальному полю

```sql
CREATE TABLE product_sales
(
    sale_date   Date,
    region      LowCardinality(String),
    product_id  UInt32,
    amount      Decimal(18, 2),
    quantity    UInt32
)
ENGINE = MergeTree()
PARTITION BY region
ORDER BY (product_id, sale_date)
SETTINGS index_granularity = 8192;
```

**Когда использовать:**
- Данные чётко разделены по небольшому числу категорий (< 100).
- Часто нужно полностью удалять/заменять данные по категории.
- Запросы почти всегда фильтруют по этому полю.

### 4.5 Составное партиционирование

```sql
CREATE TABLE metrics
(
    ts          DateTime,
    datacenter  LowCardinality(String),
    service     LowCardinality(String),
    metric_name LowCardinality(String),
    value       Float64
)
ENGINE = MergeTree()
PARTITION BY (toYYYYMM(ts), datacenter)
ORDER BY (service, metric_name, ts)
SETTINGS index_granularity = 8192;
```

---

## 5. Управление партициями: DDL-команды

Помните, что мы чаще всего работаем с кластерным ClickHouse. Ниже опущен синтаксис **on cluster cluster_name**, но его обязательно необходимо добавлять. 

### 5.1 Просмотр партиций

```sql
-- Список всех партиций таблицы
SELECT
    partition,
    partition_id,
    count()         AS parts_count,
    sum(rows)       AS total_rows,
    formatReadableSize(sum(bytes_on_disk)) AS size_on_disk,
    min(min_date)   AS min_date,
    max(max_date)   AS max_date
FROM system.parts
WHERE
    database = 'my_database'
    AND table = 'events'
    AND active = 1
GROUP BY partition, partition_id
ORDER BY partition;
```

### 5.2 Удаление партиции

```sql
-- Удалить партицию безвозвратно
ALTER TABLE events DROP PARTITION '202401';

-- Удалить партицию за конкретный день (если партиционирование по дням)
ALTER TABLE events DROP PARTITION '20240115';

-- Удалить составную партицию
ALTER TABLE metrics DROP PARTITION ('202401', 'eu-west-1');
```

### 5.3 Отключение (DETACH) и подключение (ATTACH) партиции

```sql
-- Отключить партицию (данные не удаляются, перемещаются в /detached)
ALTER TABLE events DETACH PARTITION '202312';

-- Посмотреть отключённые парты/партиции
SELECT *
FROM system.detached_parts
WHERE database = 'my_database' AND table = 'events';

-- Подключить партицию обратно
ALTER TABLE events ATTACH PARTITION '202312';

-- Удалить detached партицию с диска
ALTER TABLE events DROP DETACHED PARTITION '202312'
SETTINGS allow_drop_detached = 1;
```

### 5.4 Заморозка партиции (backup)

```sql
-- Создать снапшот партиции (hardlinks в /shadow)
ALTER TABLE events FREEZE PARTITION '202401';

-- Заморозить всю таблицу
ALTER TABLE events FREEZE;

-- Заморозить с именем снапшота
ALTER TABLE events FREEZE PARTITION '202401' WITH NAME 'backup_jan_2024';
```

### 5.5 Перемещение партиции между таблицами

```sql
-- Предварительно создаём таблицу-архив с такой же схемой
CREATE TABLE events_archive AS events
ENGINE = MergeTree()
PARTITION BY toYYYYMM(event_date)
ORDER BY (event_type, user_id, event_date);

-- Переместить партицию из основной таблицы в архивную (атомарно, без копирования данных)
ALTER TABLE events MOVE PARTITION '202301' TO TABLE events_archive;

-- Копировать партицию (данные копируются, оригинал остаётся)
ALTER TABLE events_archive ATTACH PARTITION '202301' FROM events;
```

### 5.6 Перемещение партиции на другой диск/том

```sql
-- Переместить партицию на том 'cold_storage' (настроенный в storage_policy)
ALTER TABLE events MOVE PARTITION '202301' TO VOLUME 'cold_storage';

-- Переместить партицию на конкретный диск
ALTER TABLE events MOVE PARTITION '202301' TO DISK 's3_disk';

-- Переместить part (не партицию) на другой том
ALTER TABLE events MOVE PART '202301_1_100_5' TO VOLUME 'cold_storage';
```

### 5.7 Замена партиции (атомарная замена данных)

Такая операция очень помогает в случае, если необходимо произвести большой UPDATE/DELETE. Вместо создания мутаций, имеет смысл создать рядом такую же таблицу, залить обновленные данные туда и сделать replace(аналог exchange, только в ClickHouse данные не меняются местами, а копируются из "новой" таблицы в "старую"). 

```sql
-- Подготовить новые данные во временной таблице. ДОБАВИТЬ engine и order by(для MergeTree)
CREATE TABLE events_staging AS events;

INSERT INTO events_staging
SELECT * FROM events WHERE toYYYYMM(event_date) = 202401
-- ... с применением трансформаций

-- Атомарно заменить партицию в основной таблице
ALTER TABLE events REPLACE PARTITION '202401' FROM events_staging;

-- Удалить временную таблицу
DROP TABLE events_staging;
```

---

## 6. Системные таблицы для мониторинга

### 6.1 system.parts — детальная информация о партах (не школьных, не путать)

```sql
SELECT
    partition,
    name                                        AS part_name,
    active,
    rows,
    formatReadableSize(bytes_on_disk)           AS size,
    formatReadableSize(data_compressed_bytes)   AS compressed,
    formatReadableSize(data_uncompressed_bytes) AS uncompressed,
    round(data_compressed_bytes / data_uncompressed_bytes, 3) AS compression_ratio,
    modification_time,
    min_date,
    max_date,
    marks
FROM system.parts
WHERE database = 'my_database'
  AND table = 'events'
  AND active = 1
ORDER BY partition, name;
```

### 6.2 Размер партиций в сводном виде

```sql
SELECT
    partition,
    count()                                      AS parts,
    sum(rows)                                    AS rows,
    formatReadableSize(sum(bytes_on_disk))        AS disk_size,
    formatReadableSize(sum(data_compressed_bytes)) AS compressed,
    round(
        sum(data_compressed_bytes) * 100.0 /
        nullIf(sum(data_uncompressed_bytes), 0), 1
    )                                            AS compression_pct
FROM system.parts
WHERE database = 'my_database'
  AND table = 'events'
  AND active = 1
GROUP BY partition
ORDER BY partition DESC;
```

### 6.3 Мониторинг слияний (merges)

```sql
SELECT
    database,
    table,
    partition_id,
    result_part_name,
    elapsed,
    progress,
    num_parts,
    formatReadableSize(total_size_bytes_compressed) AS total_size,
    formatReadableSize(bytes_read_uncompressed)     AS read,
    formatReadableSize(bytes_written_uncompressed)  AS written
FROM system.merges
WHERE database = 'my_database'
ORDER BY elapsed DESC;
```

### 6.4 Мониторинг мутаций

```sql
SELECT
    database,
    table,
    mutation_id,
    command,
    create_time,
    is_done,
    parts_to_do,
    latest_failed_part
FROM system.mutations
WHERE database = 'my_database'
ORDER BY create_time DESC
LIMIT 20;
```

### 6.5 История операций с партициями

```sql
SELECT
    event_time,
    event_type,
    database,
    table,
    partition_id,
    part_name,
    part_type,
    disk_name,
    rows,
    formatReadableSize(size_in_bytes) AS size
FROM system.part_log
WHERE database = 'my_database'
  AND table = 'events'
  AND event_time >= now() - INTERVAL 1 DAY
ORDER BY event_time DESC
LIMIT 50;
```

---

## 7. Оптимизация запросов с помощью партиций

### 7.1 Partition pruning — как это работает

ClickHouse исключает из чтения партиции, которые не могут содержать данные, подходящие под условие `WHERE`. Это работает **только** если условие `WHERE` содержит выражение, совпадающее с ключом партиции. Плюс, здесь нужна вставка про выбор верного ключа order by, от которого сильно зависит и качество сортировки(с последующей выборкой), и уровень сжатия и многое другое. Добавлю в отдельной статье. 

```sql
-- ✅ Partition pruning сработает: фильтр по полю event_date, ключ = toYYYYMM(event_date)
SELECT count()
FROM events
WHERE event_date >= '2024-01-01' AND event_date < '2024-02-01';

-- ❌ Partition pruning НЕ сработает: функция toYear не совпадает с toYYYYMM
SELECT count()
FROM events
WHERE toYear(event_date) = 2024;
-- Будут прочитаны все партиции!
```

### 7.2 Проверка partition pruning через EXPLAIN

```sql
-- Посмотреть, сколько партиций будет прочитано
EXPLAIN PIPELINE
SELECT count()
FROM events
WHERE event_date >= '2024-01-01' AND event_date < '2024-02-01';

-- Более детальный анализ
EXPLAIN indexes = 1
SELECT count()
FROM events
WHERE event_date >= '2024-01-01' AND event_date < '2024-02-01';
```


### 7.3 Запрос к конкретной партиции напрямую

```sql
-- Чтение только из указанных партиций (синтаксис ClickHouse)
SELECT *
FROM events
WHERE _partition_id IN ('202401', '202402')
LIMIT 1000;
```

### 7.4 Параллельный запрос по партициям

Чаще всего, такие настройки проведены с серверной стороны ClickHouse и помечены readonly. Но попытаться всегда можете)

```sql
-- Настройка уровня параллелизма для запросов по партициям
SELECT count()
FROM events
WHERE event_date >= '2024-01-01'
SETTINGS max_threads = 8, read_in_order_optimization_result_max_rows = 0;
```

---

## 8. TTL и автоматическое удаление партиций

Очень полезная настройка. В ClickHouse в целом много вещей можно отдать базе в работу, чтобы самому думать не приходилось. TTL, спец. движки MergeTree-семейства или дополнительных. В доке, в правом нижнем углу, есть прекрасный AI-помощник, который аккумулирует информацию со всех доступных источников, связанных с БД. Можете спросить у него, не реализован ли запрашиваемый вами функционал (в разумных пределах). На крайний случай, всегда есть голова автора этой статьи. 

### 8.1 TTL на уровне строк

```sql
CREATE TABLE session_data
(
    session_id  UUID,
    user_id     UInt64,
    created_at  DateTime,
    data        String
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(created_at)
ORDER BY (user_id, created_at)
-- Удалять строки старше 90 дней
TTL created_at + INTERVAL 90 DAY DELETE
SETTINGS index_granularity = 8192;
```

### 8.2 TTL с перемещением на cold-хранилище

Удобно, но не везде реализовано.

```sql
CREATE TABLE events_tiered
(
    event_date  Date,
    user_id     UInt64,
    event_type  LowCardinality(String),
    payload     String
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(event_date)
ORDER BY (user_id, event_date)
TTL
    -- Через 3 месяца переместить на warm-диск
    event_date + INTERVAL 3 MONTH TO VOLUME 'warm',
    -- Через 1 год переместить на cold-диск (S3)
    event_date + INTERVAL 1 YEAR TO VOLUME 'cold',
    -- Через 3 года удалить
    event_date + INTERVAL 3 YEAR DELETE
SETTINGS index_granularity = 8192;
```

### 8.3 TTL с агрегацией (свёртка данных)

```sql
CREATE TABLE metrics_rollup
(
    ts          DateTime,
    service     LowCardinality(String),
    metric      LowCardinality(String),
    value_sum   Float64,
    value_count UInt64
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(ts)
ORDER BY (service, metric, ts)
-- Агрегировать старые данные (GROUP BY округлённое время)
TTL toStartOfHour(ts) + INTERVAL 30 DAY
    GROUP BY toStartOfHour(ts), service, metric
    SET
        value_sum   = sum(value_sum),
        value_count = sum(value_count)
SETTINGS index_granularity = 8192;
```

### 8.4 Управление TTL

```sql
-- Принудительно применить TTL ко всей таблице (не ждать фоновый процесс)
ALTER TABLE events MATERIALIZE TTL;

-- Изменить TTL для существующей таблицы
ALTER TABLE session_data
    MODIFY TTL created_at + INTERVAL 180 DAY DELETE;

-- Удалить TTL
ALTER TABLE session_data REMOVE TTL;
```

---

## 9. Репликация и партиции

### 9.1 Создание реплицируемой таблицы с партиционированием

```sql
CREATE TABLE events_replicated ON CLUSTER '{cluster}'
(
    event_date  Date,
    user_id     UInt64,
    event_type  LowCardinality(String),
    payload     String
)
ENGINE = ReplicatedMergeTree(
    '/clickhouse/{cluster}/tables/{shard}/events_replicated',
    '{replica}'
)
PARTITION BY toYYYYMM(event_date)
ORDER BY (user_id, event_date)
SETTINGS index_granularity = 8192;
```

### 9.2 Операции с партициями на кластере

```sql
-- Удалить партицию на всех шардах кластера
ALTER TABLE events_replicated ON CLUSTER '{cluster}'
    DROP PARTITION '202301';

-- Переместить партицию на кластере
ALTER TABLE events_replicated ON CLUSTER '{cluster}'
    MOVE PARTITION '202301' TO VOLUME 'cold_storage';
```

### 9.3 Fetch партиции с другой реплики

```sql
-- Если реплика отстала, можно вручную скачать партицию
ALTER TABLE events_replicated
    FETCH PARTITION '202401'
    FROM 'zookeeper_path_to_source_shard';
```

---

## 10. Практические примеры и антипаттерны

### 10.1 Полный пример: таблица событий с жизненным циклом

```sql
-- Создание таблицы
CREATE TABLE user_events
(
    event_date      Date,
    event_time      DateTime,
    user_id         UInt64,
    session_id      UUID,
    event_type      LowCardinality(String),
    page            String,
    referrer        String,
    ip              IPv4,
    user_agent      String,
    props           Map(String, String)
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(event_date)
ORDER BY (user_id, event_date, event_time)
TTL event_date + INTERVAL 2 YEAR DELETE
SETTINGS
    index_granularity = 8192,
    ttl_only_drop_parts = 1,  -- удалять целые parts, а не строки (быстрее)
    merge_with_ttl_timeout = 86400;

-- Вставка данных
INSERT INTO user_events
SELECT
    today() - rand() % 365           AS event_date,
    now() - rand() % (365 * 86400)   AS event_time,
    rand() % 1000000                 AS user_id,
    generateUUIDv4()                 AS session_id,
    ['click', 'view', 'scroll', 'submit'][rand() % 4 + 1] AS event_type,
    '/page/' || toString(rand() % 100) AS page,
    'https://google.com'             AS referrer,
    toIPv4('192.168.1.' || toString(rand() % 255)) AS ip,
    'Mozilla/5.0'                    AS user_agent,
    map('key1', 'val1')              AS props
FROM numbers(1000000);

-- Проверка распределения по партициям
SELECT
    partition,
    count()   AS parts,
    sum(rows) AS rows,
    formatReadableSize(sum(bytes_on_disk)) AS size
FROM system.parts
WHERE database = currentDatabase()
  AND table = 'user_events'
  AND active = 1
GROUP BY partition
ORDER BY partition;
```

### 10.2 Антипаттерны: чего избегать

```sql
-- ❌ АНТИПАТТЕРН 1: слишком мелкие партиции (по часам или минутам)
-- Создаёт сотни тысяч parts, убивает производительность, может приводить к падениям БД
CREATE TABLE bad_table_1 (ts DateTime, val Float64)
ENGINE = MergeTree()
PARTITION BY toStartOfHour(ts)  -- ПЛОХО!
ORDER BY ts;

-- ✅ ПРАВИЛЬНО: партиции по дням или месяцам
CREATE TABLE good_table_1 (ts DateTime, val Float64)
ENGINE = MergeTree()
PARTITION BY toYYYYMMDD(toDate(ts))  -- или toYYYYMM
ORDER BY ts;

-- ❌ АНТИПАТТЕРН 2: партиционирование по высококардинальному полю
CREATE TABLE bad_table_2 (user_id UInt64, val Float64)
ENGINE = MergeTree()
PARTITION BY user_id  -- ПЛОХО! Миллионы партиций
ORDER BY user_id;

-- ✅ ПРАВИЛЬНО: бакетирование
CREATE TABLE good_table_2 (user_id UInt64, val Float64)
ENGINE = MergeTree()
PARTITION BY intDiv(user_id, 1000000)  -- ~ 1000 партиций при 1B пользователей
ORDER BY user_id;

-- ❌ АНТИПАТТЕРН 3: дублирование поля партиции в ORDER BY без необходимости
CREATE TABLE bad_table_3 (dt Date, user_id UInt64)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(dt)
ORDER BY (toYYYYMM(dt), user_id, dt);  -- toYYYYMM(dt) в ORDER BY лишнее

-- ✅ ПРАВИЛЬНО: ORDER BY только для фактических колонок
CREATE TABLE good_table_3 (dt Date, user_id UInt64)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(dt)
ORDER BY (user_id, dt);

-- ❌ АНТИПАТТЕРН 4: использование UUID как ключа партиции
CREATE TABLE bad_table_4 (id UUID, val String)
ENGINE = MergeTree()
PARTITION BY id  -- UUID → миллиарды уникальных партиций!
ORDER BY id;
```

### 10.3 Диагностика проблем с партициями

```sql
-- Найти таблицы с слишком большим числом parts (> 300 active parts в партиции)
SELECT
    database,
    table,
    partition,
    count() AS parts_count
FROM system.parts
WHERE active = 1
GROUP BY database, table, partition
HAVING parts_count > 300
ORDER BY parts_count DESC;

-- Найти "сломанные" parts
SELECT database, table, name, reason
FROM system.detached_parts
WHERE reason != 'broken_on_start' AND reason != '';

-- Количество активных parts на таблицу
SELECT
    database,
    table,
    count()   AS active_parts,
    sum(rows) AS total_rows,
    formatReadableSize(sum(bytes_on_disk)) AS total_size
FROM system.parts
WHERE active = 1
GROUP BY database, table
ORDER BY active_parts DESC
LIMIT 20;

-- Принудительно запустить оптимизацию (слияние) партиции
OPTIMIZE TABLE events PARTITION '202401' FINAL;

-- Оптимизировать всю таблицу
OPTIMIZE TABLE events FINAL;
```

---

## Краткая памятка

```
Правила партиционирования ClickHouse
══════════════════════════════════════

✅  1, максимум 2 поля в PARTITION BY
✅  10–2000 активных партиций на таблицу
✅  Партиция = одна единица удаления/архивирования
✅  ORDER BY — для фильтрации и поиска внутри партиции
✅  TTL + VOLUME — для автоматического тиринга
✅  EXPLAIN indexes=1 — для проверки partition pruning

❌  Высококардинальные поля в PARTITION BY
❌  Часы/минуты как ключ партиции
❌  Одна таблица с > 10 000 active parts суммарно
❌  UUID/hash как ключ партиции
```
