# GOAL-07 Операционная наблюдаемость и трассировка обращений

**Формулировка:** обнаруживать деградацию и недоступность провайдеров раньше пользователей и восстанавливать полный путь обращения: внутренний ключ → решение продукта (кэш/отказ/обращение к провайдеру) → ответ провайдера.

**Метрики:** время обнаружения деградации; доля обращений с восстановимым полным путём; время разбора инцидента.

**Граница:** это эксплуатационная диагностика, а не бухгалтерский учёт потребления. Трассировка не заменяет реестр потребления из [GOAL-02](GOAL-02-consumption-accounting-and-reconciliation.md).

## Трассировка

- Цели: [GOAL-02](GOAL-02-consumption-accounting-and-reconciliation.md), [GOAL-04](GOAL-04-resilience-to-provider-downtime.md)
- Драйверы: [DRV-05](../02-drivers/DRV-05-blind-until-user-complaints.md)
- Стейкхолдеры: [SH-03](../03-stakeholders/SH-03-information-system-owner.md), [SH-04](../03-stakeholders/SH-04-product-administrator.md), [SH-07](../03-stakeholders/SH-07-information-security.md)
