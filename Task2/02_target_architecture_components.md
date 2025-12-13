# Новые блоки архитектуры для Privacy By Design

## 1. Обзор новых компонентов

В целевой архитектуре системы "Медикаменте" добавлены специализированные компоненты для обеспечения Privacy By Design на всех уровнях системы.

## 2. Privacy Control Layer (Слой управления приватностью)

### 2.1. Назначение
Централизованный компонент для управления политиками приватности и обеспечения их соблюдения во всей системе.

### 2.2. Основные функции

#### Управление политиками приватности
- Хранение и версионирование политик приватности
- Применение политик к операциям с данными
- Валидация соответствия операций политикам
- Блокировка операций, нарушающих политики

#### Интеграция с другими компонентами
- Координация работы всех компонентов приватности
- Единая точка входа для проверки политик
- Централизованное логирование нарушений

#### Управление рисками
- Оценка рисков приватности для новых операций
- Предупреждение о потенциальных нарушениях
- Рекомендации по снижению рисков

### 2.3. Технические характеристики

- **Технологии**: Java, Spring Boot, PostgreSQL
- **Интеграции**: 
  - REST API для всех сервисов
  - Event-driven архитектура (Kafka)
- **Масштабируемость**: Горизонтальное масштабирование
- **Производительность**: Кэширование политик в Redis

### 2.4. API

```yaml
POST /api/v1/privacy/validate
  Request:
    operation: "read"
    data_type: "phi"
    user_id: "user123"
    resource_id: "patient456"
  Response:
    allowed: true
    policies_applied: ["abac_patient_access", "encryption_required"]
    risk_level: "low"

GET /api/v1/privacy/policies
  Response:
    policies: [
      {
        id: "policy_001",
        name: "Medical Data Access",
        rules: [...]
      }
    ]
```

## 3. Data Classification Service (Сервис классификации данных)

### 3.1. Назначение
Автоматическая классификация и тегирование данных по уровню конфиденциальности и типу.

### 3.2. Основные функции

#### Автоматическая классификация
- Анализ содержимого данных (ML-модели)
- Определение типа данных (PII, PHI, финансовые)
- Присвоение уровня конфиденциальности
- Определение требований законодательства

#### Тегирование данных
- Применение тегов к данным
- Наследование тегов при копировании
- Обновление тегов при изменении данных
- Валидация тегов

#### Интеграция с хранилищами
- Классификация данных в БД
- Тегирование файлов в объектном хранилище
- Синхронизация тегов между системами

### 3.3. Технические характеристики

- **Технологии**: Python (ML), Java (API), PostgreSQL
- **ML модели**: 
  - NLP для анализа текстов
  - Pattern matching для структурированных данных
- **Производительность**: Асинхронная обработка, очереди задач

### 3.4. API

```yaml
POST /api/v1/classification/classify
  Request:
    data: "Иванов Иван Иванович, 01.01.1980"
    context: "patient_registration"
  Response:
    classification: {
      data_type: "pii_basic",
      confidentiality: "high",
      tags: ["confidentiality:high", "data_type:pii_basic", "legal:152fz"]
    }

POST /api/v1/classification/tag
  Request:
    entity_type: "file"
    entity_id: "file123"
    tags: ["confidentiality:critical", "data_type:phi"]
```

## 4. Access Control Service (Сервис контроля доступа)

### 4.1. Назначение
Управление доступом к данным на основе ролей (RBAC) и атрибутов (ABAC).

### 4.2. Основные функции

#### RBAC (Role-Based Access Control)
- Управление ролями и правами
- Применение ролевых политик
- Иерархия ролей

#### ABAC (Attribute-Based Access Control)
- Управление доступом на основе атрибутов
- Динамическая проверка прав
- Контекстные политики (время, местоположение)

#### Гибридный подход
- RBAC для базовых данных
- ABAC для медицинских данных
- Комбинирование подходов

### 4.3. Технические характеристики

- **Технологии**: Java, Open Policy Agent (OPA), Keycloak
- **Хранение политик**: OPA policies, PostgreSQL
- **Производительность**: Кэширование решений, быстрая проверка

### 4.4. API

```yaml
POST /api/v1/access/check
  Request:
    user_id: "doctor123"
    resource_type: "medical_record"
    resource_id: "patient456"
    action: "read"
  Response:
    allowed: true
    reason: "user_is_treating_doctor"
    attributes_checked: ["patient_id", "doctor_id", "treatment_relationship"]

GET /api/v1/access/permissions/{user_id}
  Response:
    permissions: [
      {
        resource_type: "medical_record",
        actions: ["read", "write"],
        conditions: ["own_patients_only"]
      }
    ]
```

## 5. Data Minimization Service (Сервис минимизации данных)

### 5.1. Назначение
Обеспечение принципа минимизации данных - сбор и хранение только необходимых данных.

### 5.2. Основные функции

#### Валидация сбора данных
- Проверка необходимости сбора данных
- Предупреждение о избыточных данных
- Блокировка сбора данных без обоснования

#### Обезличивание данных
- Автоматическое обезличивание для аналитики
- k-anonymity
- Differential Privacy
- Агрегация данных

#### Удаление избыточных данных
- Поиск дубликатов
- Удаление неиспользуемых данных
- Оптимизация хранения

### 5.3. Технические характеристики

- **Технологии**: Python, Apache Spark (для больших объёмов)
- **Алгоритмы**: k-anonymity, differential privacy
- **Интеграция**: С аналитическим слоем

### 5.4. API

```yaml
POST /api/v1/minimization/validate
  Request:
    data_fields: ["fio", "birth_date", "phone", "address", "workplace"]
    purpose: "patient_registration"
  Response:
    required_fields: ["fio", "birth_date", "phone"]
    optional_fields: ["address", "workplace"]
    recommendations: ["address not required for basic registration"]

POST /api/v1/minimization/anonymize
  Request:
    data: {...}
    method: "k_anonymity"
    k: 5
  Response:
    anonymized_data: {...}
    privacy_level: "high"
```

## 6. Consent Management Service (Сервис управления согласиями)

### 6.1. Назначение
Управление согласиями пользователей на обработку персональных данных в соответствии с 152-ФЗ.

### 6.2. Основные функции

#### Хранение согласий
- Хранение согласий с временными метками
- Версионирование согласий
- Хранение доказательств согласия

#### Проверка согласий
- Проверка наличия согласия перед обработкой
- Проверка актуальности согласия
- Проверка объёма согласия

#### Управление согласиями
- Отзыв согласий
- Изменение объёма согласия
- Уведомление о необходимости согласия

### 6.3. Технические характеристики

- **Технологии**: Java, PostgreSQL, Blockchain (опционально для доказательств)
- **Хранение**: Неизменяемое хранилище согласий
- **Интеграция**: С Privacy Control Layer

### 6.4. API

```yaml
POST /api/v1/consent/create
  Request:
    user_id: "patient123"
    purposes: ["treatment", "billing"]
    data_types: ["pii", "phi"]
    expiry_date: "2025-12-31"
  Response:
    consent_id: "consent456"
    status: "active"

GET /api/v1/consent/check
  Request:
    user_id: "patient123"
    purpose: "treatment"
    data_type: "phi"
  Response:
    has_consent: true
    consent_id: "consent456"
    valid_until: "2025-12-31"

POST /api/v1/consent/revoke
  Request:
    consent_id: "consent456"
  Response:
    status: "revoked"
    data_deletion_initiated: true
```

## 7. Data Lifecycle Management Service (Сервис управления жизненным циклом)

### 7.1. Назначение
Управление жизненным циклом данных от создания до удаления.

### 7.2. Основные функции

#### Политики хранения
- Определение сроков хранения для разных типов данных
- Автоматическое применение политик
- Уведомления о приближении срока удаления

#### Удаление данных
- Автоматическое удаление устаревших данных
- Удаление по запросу пользователя
- Безопасное удаление (overwrite)

#### Архивация данных
- Архивация данных перед удалением
- Восстановление из архива
- Шифрование архивов

### 7.3. Технические характеристики

- **Технологии**: Java, PostgreSQL, Object Storage
- **Планировщик**: Quartz для задач по расписанию
- **Безопасность**: Безопасное удаление (DoD 5220.22-M)

### 7.4. API

```yaml
POST /api/v1/lifecycle/delete
  Request:
    user_id: "patient123"
    data_types: ["pii", "phi"]
  Response:
    deletion_id: "del789"
    status: "in_progress"
    estimated_completion: "2024-01-20T15:00:00Z"

GET /api/v1/lifecycle/retention/{data_type}
  Response:
    retention_period_days: 3650
    auto_delete: true
    archive_before_delete: true

POST /api/v1/lifecycle/schedule
  Request:
    data_type: "phi"
    retention_days: 3650
    auto_delete: true
```

## 8. Transparency & Audit Service (Сервис прозрачности и аудита)

### 8.1. Назначение
Обеспечение прозрачности обработки данных и полного аудита всех операций.

### 8.2. Основные функции

#### Логирование операций
- Логирование всех операций с данными
- Структурированные логи
- Хранение логов в защищённом хранилище

#### Аналитика доступа
- Анализ паттернов доступа
- Выявление подозрительной активности
- Генерация отчётов

#### Прозрачность для пользователей
- API для получения информации о доступе
- Дашборды для пользователей
- Уведомления о доступе к данным

### 8.3. Технические характеристики

- **Технологии**: Java, Elasticsearch, Kibana, Kafka
- **Хранение логов**: Elasticsearch (горячие данные), S3 (холодные данные)
- **Аналитика**: Machine Learning для обнаружения аномалий

### 8.4. API

```yaml
GET /api/v1/audit/access/{user_id}
  Request:
    user_id: "patient123"
    date_from: "2024-01-01"
    date_to: "2024-01-31"
  Response:
    accesses: [
      {
        timestamp: "2024-01-15T10:30:00Z",
        accessed_by: "doctor456",
        resource_type: "medical_record",
        action: "read",
        purpose: "treatment"
      }
    ]

GET /api/v1/audit/suspicious
  Response:
    suspicious_activities: [
      {
        user_id: "user789",
        activity: "unusual_access_pattern",
        risk_score: 0.85,
        timestamp: "2024-01-20T14:00:00Z"
      }
    ]

POST /api/v1/audit/log
  Request:
    user_id: "user123"
    action: "read"
    resource_type: "medical_record"
    resource_id: "patient456"
    result: "allowed"
```

## 9. Интеграция компонентов

### 9.1. Архитектура взаимодействия

```
                    Privacy Control Layer
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
   Data Classif.    Access Control    Consent Mgmt
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
  Data Minimization  Lifecycle Mgmt   Transparency
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
                    Application Services
```

### 9.2. Последовательность операций

1. **Запрос доступа к данным**:
   - Privacy Control Layer получает запрос
   - Проверка согласия (Consent Management)
   - Проверка прав доступа (Access Control)
   - Валидация политик приватности
   - Логирование (Transparency & Audit)

2. **Создание данных**:
   - Классификация данных (Data Classification)
   - Применение тегов
   - Валидация минимизации (Data Minimization)
   - Установка политик жизненного цикла (Lifecycle Management)
   - Логирование создания

3. **Обработка данных**:
   - Проверка политик (Privacy Control Layer)
   - Применение мер защиты на основе тегов
   - Аудит операций
   - Обновление метаданных

## 10. Развёртывание и масштабирование

### 10.1. Микросервисная архитектура
- Каждый компонент - отдельный микросервис
- Независимое масштабирование
- Resilience patterns (circuit breaker, retry)

### 10.2. Контейнеризация
- Docker контейнеры
- Kubernetes для оркестрации
- Helm charts для развёртывания

### 10.3. Мониторинг
- Prometheus для метрик
- Grafana для визуализации
- ELK для логов
- Jaeger для трейсинга

