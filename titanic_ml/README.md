# Titanic ML

## Используемые модели и файлы

| Модель              | Файл |
|--------------------|------|
| Logistic Regression | `Logistic_Regression.ipynb` |
| Decision Tree       | `Decision_Tree.ipynb` |
| Random Forest       | `Random_Forest.ipynb` |
| Gradient Boosting   | `Gradient_Boosting.ipynb` |
| LightGBM            | `LightGBM.ipynb` |
| XGBoost             | `XGBoost.ipynb` |

## Основные этапы

- EDA 
  `EDA.ipynb`  
  Анализ структуры данных, распределений, пропусков и базовые визуализации.

- Подготовка данных 
  `Data_preparation.ipynb`  
  Предобработка, кодирование признаков, формирование train/validation выборок.

- Обучение моделей 
  Отдельные ноутбуки для каждой модели

- Результаты и сравнение 
  `Results.ipynb`  
  Сводная оценка моделей и сравнение метрик.

## Данные

Папка `data/` содержит:
- исходные CSV-файлы;
- подготовленные признаки (`X_*`);
- целевые переменные (`y_*`).

## Примечания

- Все ноутбуки используют относительные пути к данным.
- Проект ориентирован на воспроизводимый запуск из корня `titanic_ml/`.
