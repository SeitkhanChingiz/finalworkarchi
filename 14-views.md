# 14. Представления архитектуры

## 14a. Функциональное представление
![Conceptual architecture](diagrams/14a-diagram.png)

## 14b. Информационное представление (ключевые модели и хранилища)
- PII (email/phone) живёт отдельно
- Workout raw и агрегаты разделены
- Social и geo-поиск имеют разные профили хранения (geo - TTL)
![Conceptual architecture](diagrams/14b-diagram.png)

## 14c. Concurrency (ключевая асинхронная цепочка)
- Cмысл: пользователь получает быстрый ответ, остальное догоняет
![Conceptual architecture](diagrams/14c-diagram.png)

## 14d. Инфраструктурное представление (упрощённо)
- Цель: показать DevOps-логику без перегруза деталями
![Conceptual architecture](diagrams/14d-diagram.png)

## 14e. Безопасность (модель зон и контроль доступа)
- Основная идея: внешний мир видит только Gateway. PII и consent в отдельном контуре
![Conceptual architecture](diagrams/14e-diagram.png)
