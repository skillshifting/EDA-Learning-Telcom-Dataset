
# Telco Customer Churn Prediction

Predicting which telecom customers are likely to churn using machine learning.

## Dataset

[Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) — 7,043 customers, 21 features.

## Models & Results

| Model                         | ROC-AUC        | Recall (class 1) | FN (missed churners) |
| ----------------------------- | -------------- | ---------------- | -------------------- |
| **Logistic Regression** | **0.77** | **0.83**   | **65**         |
| Gradient Boosting (XGBoost)   | 0.73           | 0.70             | 133                  |
| Random Forest                 | 0.69           | 0.47             | 198                  |

**Winner: Logistic Regression** — fewest missed churners (FN=65), which matters most in a business context.

## Key Findings (SHAP)

* **Tenure** — the strongest retention factor: longer customers are far less likely to leave
* **Monthly Charges** — high prices increase churn risk
* **Two-year contract** — significantly reduces churn probability

## Business Recommendation

Target retention campaigns at customers who are:

1. New (first 6–12 months)
2. On high monthly plans
3. On month-to-month contracts

## Stack

Python · scikit-learn · XGBoost · SHAP · pandas · matplotlib

---

# Предсказание оттока клиентов телеком-оператора

Предсказание того, какие клиенты телеком-оператора с наибольшей вероятностью уйдут.

## Датасет

[Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) — 7 043 клиента, 21 признак.

## Модели и результаты

| Модель                                            | ROC-AUC        | Recall (класс 1) | FN (пропущено уходящих) |
| ------------------------------------------------------- | -------------- | --------------------- | ---------------------------------------- |
| **Логистическая регрессия** | **0.77** | **0.83**        | **65**                             |
| Градиентный бустинг (XGBoost)         | 0.73           | 0.70                  | 133                                      |
| Random Forest                                           | 0.69           | 0.47                  | 198                                      |

**Победитель: Логистическая регрессия** — меньше всего пропущенных уходящих клиентов (FN=65), что важнее всего в бизнес-контексте.

## Ключевые выводы (SHAP)

* **Стаж (tenure)** — главный фактор удержания: чем дольше клиент, тем ниже риск ухода
* **Ежемесячная оплата (MonthlyCharges)** — высокая цена увеличивает отток
* **Двухлетний контракт** — существенно снижает вероятность ухода

## Бизнес-рекомендация

Направить retention-кампанию на клиентов с:

1. Низким стажем (первые 6–12 месяцев)
2. Высокой ежемесячной оплатой
3. Контрактом «месяц к месяцу»

## Стек

Python · scikit-learn · XGBoost · SHAP · pandas · matplotlib
