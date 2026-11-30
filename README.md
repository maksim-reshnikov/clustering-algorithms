cat > README.md <<'EOF'
# Clustering Algorithms and Rental Price Prediction

Учебный проект по машинному обучению,
выполненный в рамках программы Data Science
Школы 21 (Сбер).

## Постановка задачи

Исследование алгоритмов кластеризации
и их влияния на качество прогнозирования
стоимости аренды недвижимости.

## Исходные данные

- 48 343 наблюдения после предобработки.
- 36 257 наблюдений в train.
- 12 086 наблюдений в test.
- 23 базовых признака.
- 26 признаков после добавления кластерных меток.

Источник данных: RentHop.

https://www.kaggle.com/c/two-sigma-connect-rental-listing-inquiries

## Реализованный функционал

- Предварительная обработка данных.
- Самостоятельная реализация K-Means.
- Самостоятельная реализация DBSCAN.
- Сравнение Forgy и K-Means++.
- Agglomerative Clustering.
- Gaussian Mixture Models.
- Географическая визуализация кластеров.
- Формирование кластерных признаков.
- Lasso, ElasticNet и XGBoost.
- Подбор гиперпараметров через Optuna.
- Permutation Importance и Lasso Feature Selection.

## Результаты экспериментов

| Model | Test RMSE |
|---|---:|
| Lasso baseline | 990.225 |
| Lasso + MyKMeans | 891.285 |
| Lasso + sklearn KMeans | 883.670 |
| Lasso + DBSCAN | 903.660 |
| Lasso + Agglomerative | 882.595 |
| Lasso + Gaussian Mixture | 869.742 |
| XGBoost + DBSCAN | 724.934 |
| XGBoost + Combined Clusters | 672.176 |

## Best Model — XGBoost

| Metric | Train | Test |
|---|---:|---:|
| MAE | 388.248 | 422.468 |
| RMSE | 599.913 | 672.176 |
| R2 | 0.856 | 0.822 |

## Основные результаты

- Сравнение 4 алгоритмов кластеризации.
- 2 собственные реализации алгоритмов.
- 17 экспериментов с Lasso, включая baseline.
- 80 испытаний Optuna.
- Снижение RMSE относительно baseline на 32.12%.
- Сокращение количества признаков с 26 до 10.

## Feature Selection

| Feature Set | Features | Test RMSE | R2 |
|---|---:|---:|---:|
| All features | 26 | 672.176 | 0.822 |
| Top-10 Permutation | 10 | 696.572 | 0.809 |
| Top-10 Lasso | 10 | 701.019 | 0.806 |

## Технологический стек

Python, NumPy, Pandas, Scikit-learn,
XGBoost, Optuna, Matplotlib, Seaborn,
Jupyter Notebook.

## Запуск

1. Установить зависимости из requirements.txt.
2. Скачать исходный датасет RentHop.
3. Создать папку data рядом с ноутбуком.
4. Поместить train.json в папку data.
5. Открыть clustering_algorithms.ipynb.
6. Последовательно выполнить ячейки.

