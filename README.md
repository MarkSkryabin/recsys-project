# RecSys project

Учебные работы по рекомендательным системам. Автор: Скрябин Марк.

## Подготовка к КР №1

Материалы по первым пяти лекциям охватывают базовые модели, данные и оценку,
контентные рекомендации, коллаборативную фильтрацию и матричную факторизацию.

- [Конспект с формулами и примерами](Подготовка%20к%20КР1/Конспект.md)
- [Пробный тест из 25 заданий](Подготовка%20к%20КР1/Пробный%20тест.md)
- [Ответы и пошаговые решения](Подготовка%20к%20КР1/Ответы.md)

## Работа 1. Популярность и персонализация

Отчёт с выполненным кодом, таблицами, графиками и выводами:
[HW1_Скрябин_Марк.ipynb](lab_1/HW1_Скрябин_Марк.ipynb).

На MovieLens 1M сравниваются Random, MostPopular, жанровый профиль и четыре
варианта baseline predictor. Проверяется польза собственного профиля относительно
чужого, качество для трёх групп пользователей и влияние размера профиля.

## Работа 2. Протокол оценки и история пользователя

Сравниваются случайное и два временных разбиения MovieLens 1M, оценка на полном
каталоге и на выборках кандидатов, обновление жанрового профиля и четыре способа
учёта недавней истории. В ноутбуке сохранены результаты экспериментов A–E
по HitRate@10, NDCG@10 и Coverage@10.

- [Ноутбук HW2 с результатами](lab_2/HW2_Скрябин_Марк.ipynb)
- [PDF с объяснением моделей и экспериментов](lab_2/desc/HW2_объяснение.pdf)

## Запуск

Обе работы выполнены в Python 3.12 и используют один набор зависимостей.
Установите его из корня проекта.

```powershell
python -m pip install -r lab_1/requirements.txt
```

Для запуска положите `ratings.dat` и `movies.dat` в папку `data` рядом с нужным
ноутбуком. Для HW2 можно скопировать оба файла из `lab_1/data/` или получить их
из архива [MovieLens 1M](https://grouplens.org/datasets/movielens/1m/).

Откройте ноутбук с рабочим каталогом `lab_1` для HW1 или `lab_2` для HW2 и
выполните **Run All**. В HW2 разбиения, временные пороги и матрицы сохраняются
в `lab_2/data/`. Эта папка исключена из Git. Уже рассчитанные таблицы и графики
можно посмотреть в ноутбуках без повторного запуска.

HW1 также можно выполнить автоматически из корня проекта.

```powershell
python lab_1/run_notebook.py
```

## Данные и статьи

Данные: F. Maxwell Harper and Joseph A. Konstan (2015).
*The MovieLens Datasets: History and Context*.
[DOI](https://doi.org/10.1145/2827872).

Статьи к первой работе:

- Abdollahpouri et al. (2019), *The Unfairness of Popularity Bias in Recommendation*.
  [arXiv](https://arxiv.org/abs/1907.13286).
- Kowald et al. (2020), *The Unfairness of Popularity Bias in Music Recommendation:
  A Reproducibility Study*. [arXiv](https://arxiv.org/abs/1912.04696).

Статьи ко второй работе:

- Gusak et al. (2025), *Time to Split: Exploring Data Splitting Strategies for Offline
  Evaluation of Sequential Recommenders*. [arXiv](https://arxiv.org/abs/2507.16289).
- Petrov et al. (2026), *Do Sequential Recommendation Benchmarks Really Require
  Higher-Order Sequence Modelling?* [arXiv](https://arxiv.org/abs/2608.19833).
