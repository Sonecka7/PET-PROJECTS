# PET PROJECTS
# PET-PROJECTS

Учебные прокты:

| Проект | Задача и данные | Подход | Метрика | Результат | Стек |
|---|---|---|---|---|---|
| [Flight_rank](./Flight_rank) | Предсказать, какой авиабилет выберет сотрудник в командировке, и поставить его в топ-3. 18,1 млн предложений, 105 539 сессий; оценка на 17 916 отложенных сессиях ([FlightRank 2025](https://www.kaggle.com/competitions/aeroclub-recsys-2025)) | Двухэтапная схема Two-Tower → LightGBM LambdaRank и сравнение с одиночным ранкером на всех предложениях. Признаки внутри сессии, частоты выбора перевозчика и аэропорта со сглаживанием, сплит по сессиям | HitRate@3, NDCG@3, Recall@100 | **HitRate@3 = 48,39%**, NDCG@3 = 0,3938 (LightGBM на всех предложениях). Каскад — 45,33% / 0,3671, сортировка по цене — 21,84% / 0,1678 | Python, Polars, PyTorch, LightGBM, NumPy, Matplotlib |
| [Classic ML: Multilabel Classification](./Classic%20ML%3A%20Multilabel%20Classification) | Предсказать диапазон длительности поездки такси в Нью-Йорке (4 класса: <5, 5–15, 15–30, 30+ минут). 80 000 объектов на обучение, 15 000 на отложенную проверку, 25 000 на финальный сабмит | EDA и feature engineering: Haversine и манхэттенское расстояние, циклические признаки часа и дня недели, флаги аэропортов, взаимодействия расстояния со временем. Logistic Regression, KNN, XGBoost с подбором гиперпараметров; 5-fold StratifiedKFold; SHAP-анализ | Macro-F1 (из-за дисбаланса классов) | **Macro-F1 = 0,717** на отложенной выборке (CV 0,7172). KNN — 0,643, Logistic Regression — 0,622, Dummy — 0,17 | Python, pandas, NumPy, scikit-learn, XGBoost, SHAP, Matplotlib, Seaborn, Plotly |
