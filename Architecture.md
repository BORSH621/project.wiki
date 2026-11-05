# Architecture - HLD

## Диаграмма

![HLD WeatherLSTM](https://raw.githubusercontent.com/BORSH621/project/main/docs/hld.png)

- PlantUML-скрипт: [docs/hld.puml](https://github.com/BORSH621/project/blob/main/docs/hld.puml)
- Изображение: [docs/hld.png](https://github.com/BORSH621/project/blob/main/docs/hld.png)

## Акторы

| Актор | Взаимодействие |
|---|---|
| Пользователь (курьер, таксист, логист, агроном) | Запрашивает и просматривает прогноз через интерфейс прогноза. |
| Аналитик / ML-инженер | Загружает данные, запускает обучение и оценку, работает с репозиторием. |
| Администратор | Выбирает активную модель, управляет версиями и конфигурацией. |

## Компоненты

| Компонент | Модуль | Назначение | Функции |
|---|---|---|---|
| Интерфейс прогноза | src/predict.py | Приём запроса и вывод таблицы. | F6 |
| Predictor | src/predict.py | Загружает модель, получает последние наблюдения, строит прогноз на 72 ч. | F5 |
| Model Trainer | src/model.py | Строит и обучает LSTM, сохраняет веса. | F3, F7 |
| Preprocessor | src/data_loader.py | Очистка, нормализация, нарезка окон. | F2 |
| Data Loader | src/data_loader.py | Чтение CSV. | F1 |
| Config | config/ | Гиперпараметры, пути, активная версия модели. | F3, F7 |
| Evaluator | reports/ | Метрики MAE и RMSE, графики ошибок. | F4 |

## Основные потоки

1. **Обучение:** Data Loader → `data/raw` → Preprocessor → `data/processed` → Model Trainer → `models/`.
2. **Оценка:** Evaluator берёт модель из `models/` и тестовые данные из `data/processed/`, результат пишет в `reports/`.
3. **Прогноз:** Пользователь → Интерфейс → Predictor → (последние наблюдения из Data Loader, модель из `models/`) → таблица и график.
4. **Смена модели:** Администратор меняет активную версию в Config → Predictor использует её при следующем запросе.