# Fizeau — Ряженка rework

> Форк [ppkantorski/Fizeau](https://github.com/ppkantorski/Fizeau) с полной русификацией, системой пресетов и интеграцией [libryazhahand](https://github.com/Dimasick-git/libryazhahand-deko).

---

## v2.9.4

Обновлена libryazhahand. Компактный текст и элементы в оверлее. Исправлено сохранение ночных пресетов и возврат из меню. Интерфейс Fizeau.nro сохранён.

## v2.9.3

Версия **v2.9.3** обновляет Fizeau до актуальной `libryazhahand`. Оверлей получает стиль **Switch 2** по умолчанию, если он не отключён в глобальной конфигурации Ryazhahand, а меню разделено на понятные блоки: основное, режим дня и ночи, цвет, изображение и интерфейс.

Изменённые слайдеры и параметры больше не теряются при выходе кнопкой **B**: Fizeau применяет ожидающие изменения перед возвратом или закрытием экрана. Смена языка теперь заменяет текущий экран, а не добавляет его в стек, поэтому **B** всегда возвращает на ожидаемый предыдущий уровень.

Для новых установок коррекция **выключена по умолчанию**. Включите её вручную в разделе **«Основное» → «Коррекция»** только после проверки выбранного профиля и параметров изображения.

## Что это

**Fizeau** — Tesla-оверлей для Nintendo Switch (Atmosphere CFW), управляющий цветовым блоком CMU (Color Management Unit) в GPU Tegra. Позволяет прямо из любой игры мгновенно настроить:

- температуру цвета (тёплый/холодный экран)
- насыщенность, оттенок, контраст, гамму, яркость
- цветовые компоненты и фильтры
- цикл день/ночь по расписанию или вручную

---

## Возможности

### Основные
- Управление цветом экрана через CMU Tegra в реальном времени
- До 4 независимых профилей (портативный / докстанция)
- Раздельные настройки для дня и ночи в каждом профиле
- Режим периода: **Авто** / **День** / **Ночь** (переключение одной кнопкой)
- Слайдеры времени начала и конца дня (по часам)
- Сброс всех параметров одной кнопкой

### Пресеты
- **5 встроенных пресетов**: Стандарт, Яркий, Насыщенный, Ночной, Мягкий
- Сохранение текущих настроек как пользовательского пресета
- Удаление пользовательских пресетов (кнопка Y)
- Отдельный экран пресетов

### Русификация
- Полный перевод всего интерфейса на русский язык
- Кнопка переключения **RU ↔ EN** прямо в меню

### Интерфейс и сборка
- Стиль **Switch 2** из актуальной libryazhahand включён по умолчанию; пользователь может изменить глобальную настройку Ryazhahand.
- Кнопка **B** сохраняет уже изменённые параметры и только затем возвращает назад или закрывает оверлей.
- Автосборка через GitHub Actions при каждом push.
- Release `v2.9.3` создаётся из единой переменной версии `FZ_VERSION`.
- Оверлей собирается на **libryazhahand** — библиотеке интерфейса экосистемы Ряженка.

---

## Установка

1. Скачай актуальный `Fizeau.zip` из [Releases](https://github.com/Dimasick-git/Fizeau/releases)
2. Распакуй архив в **корень SD-карты** (структура папок сохранится автоматически)
3. Перезагрузи консоль
4. Открой Fizeau через Ryazhahand или другой Tesla-совместимый лаунчер.
5. Меняйте параметры слайдерами; кнопка **B** сохранит уже внесённые изменения и вернёт назад.

Конфиг хранится в `/config/fizeau/config.ini`

---

## Параметры настройки

| Параметр | Диапазон | По умолчанию |
|---|---|---|
| Температура | 1000 — 10000 K | 6500 K |
| Насыщенность | 0.0 — 2.0 | 1.0 |
| Оттенок | -1.0 — 1.0 | 0.0 |
| Контраст | 0.0 — 2.0 | 1.0 |
| Гамма | 0.0 — 5.0 | 2.4 |
| Яркость | -1.0 — 1.0 | 0.0 |

---

## Встроенные пресеты

| Пресет | Температура | Насыщенность | Яркость |
|---|---|---|---|
| Стандарт | 6500 K | 1.00 | 0.00 |
| Яркий | 6500 K | 1.30 | +0.20 |
| Насыщенный | 6500 K | 1.60 | 0.00 |
| Ночной | 3200 K | 0.90 | -0.10 |
| Мягкий | 5500 K | 0.80 | -0.10 |

---

## Сборка из исходников

### Требования
- devkitA64 (devkitPro)
- libnx

### Команды
```bash
git clone --recurse-submodules https://github.com/Dimasick-git/Fizeau.git
cd Fizeau
make -C common -j$(nproc)
make dist -j$(nproc)
# Результат: out/Fizeau.zip
```

### Автоматический релиз
```bash
git tag v1.0.0
git push origin v1.0.0
# GitHub Actions соберёт и создаст релиз автоматически
```

---

## Структура проекта

```
Fizeau/
├── overlay/          # Tesla-оверлей (основной интерфейс)
│   ├── src/
│   │   ├── main.cpp      # Весь UI и логика оверлея
│   │   ├── i18n.hpp      # Строки RU/EN
│   │   └── presets.hpp   # Система пресетов
│   └── lib/libryazhahand # Tesla-библиотека (submodule)
├── common/           # Общая библиотека (CMU, конфиг, типы)
├── sysmodule/        # Системный модуль (фоновая служба)
├── application/      # NRO-приложение
└── .github/workflows/main.yml  # CI/CD
```

---

## Зависимости

| Библиотека | Назначение |
|---|---|
| [libryazhahand](https://github.com/Dimasick-git/libryazhahand-deko) | Tesla UI (форк libultrahand) |
| [inih](https://github.com/benhoyt/inih) | Парсинг .ini файлов |
| [imgui](https://github.com/ocornut/imgui) | GUI для приложения |
| [oss-nvjpg](https://github.com/averne/oss-nvjpg) | JPEG для приложения |

---

## Основано на

- [ppkantorski/Fizeau](https://github.com/ppkantorski/Fizeau) — расширенный форк с профилями и периодами
- [averne/Fizeau](https://github.com/averne/Fizeau) — оригинальный проект

---

## Лицензия

GNU General Public License v2.0 — см. [LICENSE](LICENSE)

---

*Часть экосистемы [Ryazhenka](https://github.com/Dimasick-git) для Nintendo Switch CFW*

<!--RYAZHENKA-ECOSYSTEM-->

## 🥛 Экосистема Ryazhenka

[![Ryazhenka CFW](https://img.shields.io/badge/Ryazhenka-CFW-c55a2b?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka)
[![экосистема все проекты](https://img.shields.io/badge/%D1%8D%D0%BA%D0%BE%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%B2%D1%81%D0%B5%20%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B-3e6b48?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka#-экосистема)
[![Telegram сообщество](https://img.shields.io/badge/Telegram-%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Ryazhenkacfw)

**Fizeau** — часть **Ryazhenka CFW**, раздел «🧩 Оверлеи и библиотека».

- **Использует:** [libryazhahand-deko](https://github.com/Dimasick-git/libryazhahand-deko).
- **Используется в:** [Ryazhenka](https://github.com/Dimasick-git/Ryzhenka).
- Карта связей и все проекты — в [хабе Ryzhenka](https://github.com/Dimasick-git/Ryzhenka#-экосистема).

EN: part of the [Ryazhenka CFW](https://github.com/Dimasick-git/Ryzhenka) ecosystem for Nintendo Switch.

<!--/RYAZHENKA-ECOSYSTEM-->
