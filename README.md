<img align="right" width="126" height="112" src="./docs/pixel-network.gif" alt="Сигнал проходит через слои сети">

# Перцептрон на C++17

В этом командном проекте мы реализовали полносвязную сеть и два способа подобрать её веса. Модель можно запускать из C++ и вызывать из Python через pybind11.

[Пример на C++](main.cpp) · [Сборка](#сборка) · [Тесты](tests) · [Модуль Python](src/python_bindings.cpp)

<br clear="right">

## Как обучается сеть

| Метод | Как меняются веса |
|---|---|
| [Градиентный спуск](src/trainer/GradientTrainer.cpp) | Вычисляем градиент функции потерь и делаем шаг в сторону уменьшения ошибки |
| [Генетический алгоритм](src/trainer/GeneticTrainer.cpp) | Оцениваем несколько наборов весов и на основе лучших вариантов формируем следующее поколение |

Оба метода работают с [одной реализацией сети](src/neural_network/). Отдельно вынесены [метрики классификации](src/metrics/ClassificationMetrics.cpp) и [скрипты визуализации](scripts/).

## Сборка

Нужны CMake, компилятор C++17, Python с заголовочными файлами и доступ в сеть для pybind11.

```sh
cmake -S . -B build
cmake --build build --config Release
```

Исполняемые файлы `main` и `test_runner` находятся в `build/` (или `build/Release/` для многоконфигурационной сборки). Запускайте их из каталога сборки, где CMake размещает данные.

CMake копирует модуль Python в `nnlib.pyd` для Windows. На macOS и Linux этот шаг нужно адаптировать.

<details>
<summary>Как выглядит выборка d1 до обучения</summary>

![Двумерная выборка d1 до обучения](scripts/results/d1_2d_data.png)

</details>

Командный проект ИТМО · [Исходный репозиторий](https://sourcecraft.dev/sirchin-an/ai-project) · [Описание проекта](docs/source-readme.md)
