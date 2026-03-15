# hh-job-market-analysis

Анализ рынка вакансий для data science специалистов на основе данных с hh.ru. Парсил API, чистил данные, смотрел распределение зарплат и требования работодателей.

## Что сделано

- сбор вакансий через HH.ru API (`hh_api_parser.py`)
- чистка и обработка данных
- анализ зарплатных диапазонов по специализациям
- визуализация распределения зарплат

## Стек

- Python
- Pandas - обработка данных
- Matplotlib - визуализация
- Requests - работа с API

## Файлы

```
hh_api_parser.py       - парсер HH.ru API
hh_vacancies.csv       - собранные данные
salary_analysis.png    - график распределения зарплат
```

## Запуск

```bash
git clone https://github.com/f3n0men/hh-job-market-analysis.git
cd hh-job-market-analysis
pip install pandas matplotlib requests
python hh_api_parser.py
```
