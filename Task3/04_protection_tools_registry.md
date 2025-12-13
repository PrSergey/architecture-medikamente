# Реестр программных и аппаратных средств защиты данных

## 1. Программные средства защиты данных

### 1.1. Управление ключами и секретами

| Наименование | Назначение | Тип | Лицензия | Версия | Производитель |
|-------------|-----------|-----|----------|--------|---------------|
| HashiCorp Vault | Управление секретами и ключами шифрования | Enterprise Software | Enterprise / Open Source | 1.15+ | HashiCorp |
| AWS KMS | Управление ключами в облаке AWS | Cloud Service | Pay-as-you-go | Latest | Amazon Web Services |
| Azure Key Vault | Управление ключами в Azure | Cloud Service | Pay-as-you-go | Latest | Microsoft |
| Thales CipherTrust | Enterprise управление ключами | Enterprise Software | Commercial | Latest | Thales |

### 1.2. Шифрование данных

#### Шифрование баз данных

| Наименование | Назначение | Тип | Лицензия | Версия | Производитель |
|-------------|-----------|-----|----------|--------|---------------|
| PostgreSQL pgcrypto | Шифрование столбцов в PostgreSQL | Database Extension | Open Source | 14+ | PostgreSQL Community |
| MySQL Enterprise Encryption | Шифрование в MySQL | Database Feature | Commercial | 8.0+ | Oracle |
| SQL Server Transparent Data Encryption | TDE для SQL Server | Database Feature | Commercial | 2019+ | Microsoft |
| Oracle Advanced Security | Шифрование в Oracle | Database Feature | Commercial | 19c+ | Oracle |

#### Шифрование файлов и хранилищ

| Наименование | Назначение | Тип | Лицензия | Версия | Производитель |
|-------------|-----------|-----|----------|--------|---------------|
| MinIO Server-Side Encryption | Шифрование в объектном хранилище | Storage Feature | Open Source | Latest | MinIO |
| AWS S3 Server-Side Encryption | Шифрование в S3 | Cloud Service | Pay-as-you-go | Latest | Amazon Web Services |
| Azure Blob Storage Encryption | Шифрование в Azure Blob | Cloud Service | Pay-as-you-go | Latest | Microsoft |
| VeraCrypt | Шифрование файлов и дисков | File Encryption | Open Source | 1.26+ | IDRIX |

#### Полнодисковое шифрование

| Наименование | Назначение | Тип | Лицензия | Версия | Производитель |
|-------------|-----------|-----|----------|--------|---------------|
| BitLocker | FDE для Windows | OS Feature | Built-in | Windows 10/11, Server 2019+ | Microsoft |
| LUKS (dm-crypt) | FDE для Linux | OS Feature | Open Source | Linux kernel 2.6+ | Linux Community |
| FileVault | FDE для macOS | OS Feature | Built-in | macOS 10.3+ | Apple |

### 1.3. Защита передачи данных

#### TLS/SSL решения

| Наименование | Назначение | Тип | Лицензия | Версия | Производитель |
|-------------|-----------|-----|----------|--------|---------------|
| Nginx | Web server с TLS 1.3 | Web Server | Open Source | 1.25+ | Nginx Inc. |
| Apache HTTP Server | Web server с TLS | Web Server | Open Source | 2.4+ | Apache Foundation |
| HAProxy | Load balancer с TLS | Load Balancer | Open Source | 2.8+ | HAProxy Technologies |
| Let's Encrypt | Бесплатные SSL сертификаты | CA | Free | Latest | Internet Security Research Group |

#### Service Mesh

| Наименование | Назначение | Тип | Лицензия | Версия | Производитель |
|-------------|-----------|-----|----------|--------|---------------|
| Istio | Service mesh с mTLS | Service Mesh | Open Source | 1.19+ | Istio Community |
| Linkerd | Service mesh | Service Mesh | Open Source | 2.14+ | Linkerd |
| Consul Connect | Service mesh от HashiCorp | Service Mesh | Open Source | 1.16+ | HashiCorp |

#### VPN решения

| Наименование | Назначение | Тип | Лицензия | Версия | Производитель |
|-------------|-----------|-----|----------|--------|---------------|
| WireGuard | Современный VPN | VPN | Open Source | Latest | WireGuard |
| OpenVPN | VPN решение | VPN | Open Source / Commercial | 2.6+ | OpenVPN Inc. |
| StrongSwan | IPsec VPN | VPN | Open Source | 5.9+ | StrongSwan |

### 1.4. Управление доступом

| Наименование | Назначение | Тип | Лицензия | Версия | Производитель |
|-------------|-----------|-----|----------|--------|---------------|
| Keycloak | IAM и SSO | Identity Management | Open Source | 22.0+ | Keycloak Community |
| Open Policy Agent (OPA) | Политики доступа (ABAC) | Policy Engine | Open Source | 0.55+ | OPA Community |
| Okta | Enterprise IAM | Identity Management | Commercial | Latest | Okta |
| Auth0 | Identity as a Service | Cloud Service | Pay-as-you-go | Latest | Auth0 |

### 1.5. Мониторинг и аудит

#### Логирование и анализ

| Наименование | Назначение | Тип | Лицензия | Версия | Производитель |
|-------------|-----------|-----|----------|--------|---------------|
| Elasticsearch | Поиск и анализ логов | Search Engine | Open Source / Commercial | 8.10+ | Elastic |
| Logstash | Обработка логов | Log Processor | Open Source | 8.10+ | Elastic |
| Kibana | Визуализация логов | Visualization | Open Source | 8.10+ | Elastic |
| Loki | Логирование для Kubernetes | Log Aggregation | Open Source | 2.9+ | Grafana Labs |

#### Мониторинг метрик

| Наименование | Назначение | Тип | Лицензия | Версия | Производитель |
|-------------|-----------|-----|----------|--------|---------------|
| Prometheus | Сбор метрик | Monitoring | Open Source | 2.47+ | Prometheus Community |
| Grafana | Визуализация метрик | Visualization | Open Source | 10.2+ | Grafana Labs |
| Alertmanager | Управление алертами | Alerting | Open Source | 0.26+ | Prometheus Community |
| VictoriaMetrics | Хранилище метрик | Time Series DB | Open Source | 1.95+ | VictoriaMetrics |

#### SIEM и безопасность

| Наименование | Назначение | Тип | Лицензия | Версия | Производитель |
|-------------|-----------|-----|----------|--------|---------------|
| Wazuh | SIEM и IDS | Security | Open Source | 4.7+ | Wazuh |
| Splunk | Enterprise SIEM | Security | Commercial | Latest | Splunk |
| OSSEC | Host-based IDS | Security | Open Source | 3.7+ | OSSEC |
| Suricata | Network IDS/IPS | Security | Open Source | 7.0+ | OISF |

### 1.6. Data Loss Prevention (DLP)

| Наименование | Назначение | Тип | Лицензия | Версия | Производитель |
|-------------|-----------|-----|----------|--------|---------------|
| Apache Ranger | Управление безопасностью данных | DLP | Open Source | 2.4+ | Apache Foundation |
| Symantec DLP | Enterprise DLP | DLP | Commercial | Latest | Broadcom |
| Forcepoint DLP | Enterprise DLP | DLP | Commercial | Latest | Forcepoint |
| Digital Guardian | DLP решение | DLP | Commercial | Latest | Digital Guardian |

### 1.7. Резервное копирование

| Наименование | Назначение | Тип | Лицензия | Версия | Производитель |
|-------------|-----------|-----|----------|--------|---------------|
| Veeam Backup & Replication | Enterprise backup | Backup | Commercial | 12+ | Veeam |
| Bacula | Open source backup | Backup | Open Source | 13.0+ | Bacula Systems |
| Duplicati | Backup с шифрованием | Backup | Open Source | 2.0+ | Duplicati |
| BorgBackup | Deduplicating backup | Backup | Open Source | 1.2+ | BorgBackup |

## 2. Аппаратные средства защиты данных

### 2.1. Hardware Security Modules (HSM)

| Наименование | Назначение | Тип | Производитель | Стандарты |
|-------------|-----------|-----|---------------|-----------|
| Thales Luna HSM | Аппаратный модуль безопасности | Hardware | Thales | FIPS 140-2 Level 3 |
| SafeNet Network HSM | Сетевой HSM | Hardware | Thales | FIPS 140-2 Level 3 |
| Utimaco HSM | Аппаратный модуль безопасности | Hardware | Utimaco | FIPS 140-2 Level 3/4 |
| AWS CloudHSM | Облачный HSM | Cloud Hardware | Amazon Web Services | FIPS 140-2 Level 3 |

### 2.2. Trusted Platform Module (TPM)

| Наименование | Назначение | Тип | Производитель | Стандарты |
|-------------|-----------|-----|---------------|-----------|
| TPM 2.0 | Криптографический модуль | Chip | Various | TPM 2.0 Spec |
| Intel PTT | Platform Trust Technology | Firmware | Intel | TPM 2.0 compatible |
| AMD fTPM | Firmware TPM | Firmware | AMD | TPM 2.0 compatible |

### 2.3. Сетевые устройства безопасности

| Наименование | Назначение | Тип | Производитель | Функции |
|-------------|-----------|-----|---------------|---------|
| Cisco ASA | Firewall и VPN | Network Appliance | Cisco | Firewall, VPN, IDS/IPS |
| Fortinet FortiGate | Next-Gen Firewall | Network Appliance | Fortinet | Firewall, VPN, DLP, IPS |
| Palo Alto Networks PA | Next-Gen Firewall | Network Appliance | Palo Alto | Firewall, Threat Prevention |
| pfSense | Open source firewall | Software Appliance | Netgate | Firewall, VPN, IDS/IPS |

### 2.4. Шифрование на уровне сети

| Наименование | Назначение | Тип | Производитель | Функции |
|-------------|-----------|-----|---------------|---------|
| Hardware SSL Accelerator | Ускорение TLS | Hardware Card | Various | TLS offloading |
| Network Encryption Device | Шифрование трафика | Network Appliance | Various | Layer 2/3 encryption |

## 3. Облачные сервисы безопасности

### 3.1. AWS Security Services

| Наименование | Назначение | Тип | Стоимость |
|-------------|-----------|-----|-----------|
| AWS KMS | Управление ключами | Cloud Service | $0.03/key/month + usage |
| AWS CloudHSM | Облачный HSM | Cloud Hardware | $1.50/hour |
| AWS Secrets Manager | Управление секретами | Cloud Service | $0.40/secret/month |
| AWS WAF | Web Application Firewall | Cloud Service | $5/month + usage |
| AWS Shield | DDoS защита | Cloud Service | Free (Standard) / $3000/month (Advanced) |

### 3.2. Azure Security Services

| Наименование | Назначение | Тип | Стоимость |
|-------------|-----------|-----|-----------|
| Azure Key Vault | Управление ключами | Cloud Service | $0.03/key/month + usage |
| Azure DDoS Protection | DDoS защита | Cloud Service | $2944/month |
| Azure Firewall | Firewall | Cloud Service | $1.25/hour + data processing |
| Azure Security Center | Security monitoring | Cloud Service | Free / $15/server/month |

### 3.3. Google Cloud Security Services

| Наименование | Назначение | Тип | Стоимость |
|-------------|-----------|-----|-----------|
| Google Cloud KMS | Управление ключами | Cloud Service | $0.06/key/month + usage |
| Google Cloud Armor | DDoS защита и WAF | Cloud Service | $0.75/million requests |
| Cloud Identity | IAM | Cloud Service | $6/user/month |

## 4. Рекомендуемый набор инструментов для "Медикаменте"

### 4.1. Базовый набор (Open Source)

| Категория | Инструмент | Причина выбора |
|-----------|-----------|----------------|
| Key Management | HashiCorp Vault | Централизованное управление, интеграция |
| Database Encryption | PostgreSQL pgcrypto | Нативное решение, бесплатно |
| File Encryption | MinIO SSE | S3-совместимое, бесплатно |
| FDE | LUKS (Linux) / BitLocker (Windows) | Встроено в ОС |
| TLS | Nginx с Let's Encrypt | Бесплатные сертификаты |
| Service Mesh | Istio | mTLS для микросервисов |
| VPN | WireGuard | Быстрое и простое |
| IAM | Keycloak | Полнофункциональное, бесплатно |
| ABAC | Open Policy Agent | Гибкие политики |
| Logging | ELK Stack | Стандарт индустрии |
| Monitoring | Prometheus + Grafana | Метрики и визуализация |
| SIEM | Wazuh | Бесплатная альтернатива |
| Backup | BorgBackup | Deduplication, шифрование |

### 4.2. Расширенный набор (Enterprise)

| Категория | Инструмент | Причина выбора |
|-----------|-----------|----------------|
| Key Management | HashiCorp Vault Enterprise | Дополнительные функции |
| HSM | Thales Luna HSM | FIPS 140-2 Level 3 |
| Backup | Veeam Backup | Enterprise функции |
| SIEM | Splunk Enterprise | Расширенная аналитика |
| DLP | Apache Ranger + Custom | Специализация для медицины |
| Firewall | Fortinet FortiGate | Next-gen функции |

### 4.3. Облачный набор (Hybrid)

| Категория | Инструмент | Причина выбора |
|-----------|-----------|----------------|
| Key Management | HashiCorp Vault + AWS KMS | Hybrid подход |
| Storage Encryption | MinIO + AWS S3 SSE | On-prem + Cloud |
| Monitoring | Prometheus + CloudWatch | Гибридный мониторинг |

## 5. Стоимость и лицензирование

### 5.1. Open Source решения (бесплатно)

- HashiCorp Vault (Community)
- PostgreSQL pgcrypto
- MinIO
- LUKS / BitLocker
- Nginx
- Let's Encrypt
- Istio
- WireGuard
- Keycloak
- OPA
- ELK Stack
- Prometheus + Grafana
- Wazuh
- BorgBackup

**Общая стоимость**: $0 (только инфраструктура)

### 5.2. Enterprise решения (платно)

| Инструмент | Стоимость (примерная) |
|-----------|---------------------|
| HashiCorp Vault Enterprise | $75,000/год (до 1000 nodes) |
| Thales Luna HSM | $10,000-50,000 (hardware) |
| Veeam Backup | $1,000-5,000/год (зависит от объёма) |
| Splunk Enterprise | $150/GB/месяц |
| Fortinet FortiGate | $5,000-50,000 (hardware + license) |

### 5.3. Облачные сервисы (pay-as-you-go)

| Сервис | Стоимость (примерная) |
|--------|---------------------|
| AWS KMS | $0.03/key/месяц + $0.03/10K requests |
| AWS CloudHSM | $1.50/час |
| Azure Key Vault | $0.03/key/месяц + usage |
| Google Cloud KMS | $0.06/key/месяц + usage |

## 6. План внедрения инструментов

### Фаза 1: Базовые инструменты (1-2 месяца)
- HashiCorp Vault (Community)
- PostgreSQL pgcrypto
- MinIO с SSE
- Nginx с TLS 1.3
- Keycloak
- ELK Stack

### Фаза 2: Расширенные инструменты (2-3 месяца)
- Istio Service Mesh
- Open Policy Agent
- Prometheus + Grafana
- Wazuh SIEM
- BorgBackup

### Фаза 3: Enterprise инструменты (3-6 месяцев)
- HashiCorp Vault Enterprise (если нужно)
- HSM (если требуется FIPS 140-2)
- Veeam Backup
- Fortinet FortiGate

## 7. Критерии выбора инструментов

### 7.1. Технические критерии
- Соответствие требованиям (152-ФЗ, 323-ФЗ)
- Производительность
- Масштабируемость
- Интеграция с существующей инфраструктурой
- Поддержка стандартов (FIPS, Common Criteria)

### 7.2. Бизнес-критерии
- Стоимость (лицензии, поддержка)
- ROI (возврат инвестиций)
- Время внедрения
- Обучение персонала
- Поддержка и документация

### 7.3. Операционные критерии
- Простота управления
- Автоматизация
- Мониторинг и алертинг
- Резервное копирование и восстановление
- Обновления и патчи

