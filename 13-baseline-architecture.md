# 13. Базовая архитектура и адресация качества

## 13.1 Коротко о подходе
- Online API: быстрые операции (запись тренировки, просмотр ленты)
- Heavy/массовое: асинхронно (лидерборды, аналитика, уведомления)
- Privacy-by-default: PII отдельно, гео размыта по умолчанию
- Multi-region: home region пользователя

## 13.2 Костяк сервисов
- API Gateway (edge)
- Identity & Consent
- Workout Service
- Device Integration (ingestion/коннекторы)
- Social Service
- Matchmaking Service
- Gamification Service
- Leaderboards & Analytics Processor (консьюмеры)
- Notifications Service
- Promotions Service
- Commerce Integration (deeplink + карточки товаров)

## 13.3 Что важно по качеству (где какие QA)
**Security/Privacy:** Identity&Consent, PII Vault, geo privacy, аудит  
**Scalability/Availability:** event bus, async processors, кеши, multi-region  
**Observability:** traceId, SLO на UC-2/UC-3/UC-4

Базовый скелет (с минимумом деталей)
![Conceptual architecture](diagrams/13-diagram.png)