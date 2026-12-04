# Fizeau — Ряженка rework

Форк [ppkantorski/Fizeau](https://github.com/ppkantorski/Fizeau) для экосистемы Ryazhenka: интерфейс на русском и английском, профили экрана, настройки дня и ночи и пресеты. Оверлей использует [libryazhahand](https://github.com/Dimasick-git/libryazhahand-deko).

## Что это

**Fizeau** — Tesla-оверлей для Nintendo Switch с Atmosphère CFW. Он управляет блоком цветокоррекции CMU графического процессора Tegra и позволяет настраивать изображение, не выходя из игры:

- цветовую температуру, насыщенность, оттенок, контраст, гамму и яркость;
- цветовые компоненты, фильтры и диапазон сигнала;
- автоматический переход между дневными и ночными настройками по расписанию либо ручной выбор режима.

Коррекция отключена по умолчанию. Включите её в меню «Основное» → «Коррекция» после проверки параметров.

## Возможности

### Профили и режимы

- До четырёх профилей с отдельными дневными и ночными настройками; профиль можно назначить для портативного режима или док-станции.
- Режим периода: **Авто**, **День** или **Ночь**.
- Настройка времени начала и конца дня с шагом в один час.
- Сброс параметров профиля.

### Пресеты

- Пять встроенных пресетов: Стандарт, Яркий, Насыщенный, Ночной и Мягкий.
- Сохранение текущих настроек как пользовательского пресета.
- Пользовательские пресеты можно применить кнопкой **A** или удалить кнопкой **X**.

### Интерфейс

- Интерфейс на русском и английском языках; язык переключается в меню.
- Изменённые настройки применяются при выходе кнопкой **B**.
- Оверлей собран на библиотеке интерфейса [libryazhahand](https://github.com/Dimasick-git/libryazhahand-deko), используемой в экосистеме Ryazhenka.

## Установка

1. Скачайте актуальный `Fizeau.zip` со страницы [Releases](https://github.com/Dimasick-git/Fizeau/releases).
2. Распакуйте архив в корень SD-карты, сохранив структуру каталогов.
3. Перезагрузите консоль и откройте Fizeau через Ryazhahand или другой Tesla-совместимый лаунчер.
4. Если коррекция нужна, включите её в меню «Основное» → «Коррекция».

Архив содержит оверлей, приложение, системный модуль и начальную конфигурацию. Основной файл конфигурации устанавливается в `/config/Fizeau/config.ini`; параметры профилей можно также менять в меню оверлея.

## Параметры изображения

Указаны диапазоны и значения сброса для настроек профиля. Насыщенность, оттенок, контраст, гамма и яркость имеют отдельные значения для дня и ночи.

| Параметр | Диапазон | Значение сброса |
|---|---:|---:|
| Температура | 1000–10000 K | 6500 K |
| Насыщенность | 0.0–2.0 | 1.0 |
| Оттенок | -1.0–1.0 | 0.0 |
| Контраст | 0.0–2.0 | 1.0 |
| Гамма | 0.0–5.0 | 2.4 |
| Яркость | -1.0–1.0 | 0.0 |
| Нижняя и верхняя границы цветового диапазона | 0.0–1.0 | 0.0–1.0 |

## Встроенные пресеты

| Пресет | Температура | Насыщенность | Яркость |
|---|---:|---:|---:|
| Стандарт | 6500 K | 1.00 | 0.00 |
| Яркий | 6500 K | 1.30 | +0.20 |
| Насыщенный | 6500 K | 1.60 | 0.00 |
| Ночной | 3200 K | 0.90 | -0.10 |
| Мягкий | 5500 K | 0.80 | -0.10 |

## Сборка из исходников

### Требования

- devkitPro с devkitA64 и libnx;
- GNU Make, Git и 7-Zip (`7z`) для сборки дистрибутива;
- доступ к подмодулям проекта, включая `libryazhahand-deko`.

### Команды

```bash
git clone --recurse-submodules https://github.com/Dimasick-git/Fizeau.git
cd Fizeau
make -C common -j$(nproc)
make dist -j$(nproc)
# Архив дистрибутива: out/Fizeau.zip
```

Подмодуль `libryazhahand-deko` в CI извлекается с помощью deploy key. Для локальной сборки требуется доступ к этому репозиторию.

## Структура проекта

```text
Fizeau/
├── overlay/          # Tesla-оверлей и его интерфейс
│   ├── src/
│   │   ├── main.cpp  # Интерфейс и логика оверлея
│   │   ├── i18n.hpp  # Строки RU/EN
│   │   └── presets.hpp
│   └── lib/libryazhahand
├── common/           # Общая библиотека: CMU, конфигурация и типы
├── sysmodule/        # Системный модуль
├── application/      # Приложение Fizeau.nro
└── .github/workflows/
```

## Зависимости

| Библиотека | Назначение |
|---|---|
| [libryazhahand](https://github.com/Dimasick-git/libryazhahand-deko) | Интерфейс Tesla (форк libultrahand) |
| [inih](https://github.com/benhoyt/inih) | Разбор INI-файлов |
| [imgui](https://github.com/ocornut/imgui) | Графический интерфейс приложения |
| [oss-nvjpg](https://github.com/averne/oss-nvjpg) | Работа с JPEG в приложении |

## Основано на

- [ppkantorski/Fizeau](https://github.com/ppkantorski/Fizeau) — форк с профилями и периодами;
- [averne/Fizeau](https://github.com/averne/Fizeau) — исходный проект.

## Лицензия

GNU General Public License v2.0 — см. [LICENSE](LICENSE).

Часть экосистемы [Ryazhenka](https://github.com/Dimasick-git) для Nintendo Switch CFW.

<!--RYAZHENKA-ECOSYSTEM-->

## Экосистема Ryazhenka

[![Ryazhenka CFW](https://img.shields.io/badge/Ryazhenka-CFW-c55a2b?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka)
[![экосистема все проекты](https://img.shields.io/badge/%D1%8D%D0%BA%D0%BE%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%B2%D1%81%D0%B5%20%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B-3e6b48?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka#-экосистема)
[![Telegram сообщество](https://img.shields.io/badge/Telegram-%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Ryazhenkacfw)

**Fizeau** — часть **Ryazhenka CFW**, раздел «Оверлеи и библиотека».

- **Использует:** [libryazhahand-deko](https://github.com/Dimasick-git/libryazhahand-deko).
- **Используется в:** [Ryazhenka](https://github.com/Dimasick-git/Ryzhenka).
- Карта связей и список проектов — в [хабе Ryazhenka](https://github.com/Dimasick-git/Ryzhenka#-экосистема).

EN: part of the [Ryazhenka CFW](https://github.com/Dimasick-git/Ryzhenka) ecosystem for Nintendo Switch.

<!--/RYAZHENKA-ECOSYSTEM-->
