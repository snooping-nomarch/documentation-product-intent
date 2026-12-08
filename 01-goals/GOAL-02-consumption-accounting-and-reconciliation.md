# GOAL-02 Достоверный учёт и сверка потребления

**Формулировка:** знать, какая ИС, подразделение и внутренний ключ выполнили каждое обращение к провайдеру и когда; считать потребление по тем же правилам тарификации, что и провайдер; использовать собственные данные как источник сверки взаиморасчётов и объяснять расхождения.

**Метрики:** доля неатрибутированных обращений — ноль; доля ключей без подразделения — ноль; расхождение с актом провайдера в единицах и процентах; доля объяснённых расхождений; трудозатраты на сверку.

**Граница:** это учёт и сверка, но не [аллокация затрат](GOAL-05-cost-allocation.md) и не [планирование](GOAL-06-consumption-planning.md). Перевод в деньги и проводки — вне продукта.

## Трассировка

- Цели: [GOAL-01](GOAL-01-budget-isolation.md), [GOAL-05](GOAL-05-cost-allocation.md), [GOAL-06](GOAL-06-consumption-planning.md), [GOAL-07](GOAL-07-upstream-observability.md)
- Драйверы: [DRV-01](../02-drivers/DRV-01-no-unified-product.md)
- Стейкхолдеры: [SH-01](../03-stakeholders/SH-01-finance-controlling.md), [SH-02](../03-stakeholders/SH-02-business-unit-head.md), [SH-04](../03-stakeholders/SH-04-product-administrator.md), [SH-05](../03-stakeholders/SH-05-contract-manager.md), [SH-06](../03-stakeholders/SH-06-external-data-provider.md)
