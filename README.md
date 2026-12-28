<div align="center">

<img src="resources/olkha.png" width="88" height="88" alt="Логотип «Ольха»" />

# «Ольха» — Система бронирования и управления залом ресторана

**Десктопное приложение для хостес и управляющего рестораном на C++20, Qt 6.8 Quick/QML и SQLite 3**

[![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?style=flat-square&logo=cplusplus&logoColor=white)](https://en.cppreference.com/w/cpp/20)
[![Qt 6.8](https://img.shields.io/badge/Qt-6.8%20Quick%20%2F%20QML-41CD52?style=flat-square&logo=qt&logoColor=white)](https://www.qt.io/)
[![SQLite 3](https://img.shields.io/badge/SQLite-3%20(WAL%20%2B%203NF)-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![CI](https://github.com/pushakovroman/restaurant_booking/actions/workflows/build_windows_exe.yml/badge.svg)](https://github.com/pushakovroman/restaurant_booking/actions/workflows/build_windows_exe.yml)
[![Release](https://img.shields.io/github/v/release/pushakovroman/restaurant_booking?style=flat-square&label=release&color=e08e52)](https://github.com/pushakovroman/restaurant_booking/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

[Скачать для Windows x64 (Setup.exe / Portable.zip)](https://github.com/pushakovroman/restaurant_booking/releases/latest) · [Возможности](#ключевые-возможности) · [Инженерные решения](#инженерные-решения-и-архитектура) · [Сборка из исходников](#сборка-из-исходников-и-тесты)

</div>

---

<p align="center">
  <img src="docs/screenshots/floor_2d.png" alt="Интерактивная 2D-карта зала ресторана «Ольха»" width="100%" />
</p>

## Витрина интерфейса

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/floor_expanded.png" alt="Развёрнутый 2D-план зала" width="100%" />
      <br /><sub><b>Развёрнутый 2D-план зала (16:10)</b> — 5 зон посадки, две приватные VIP-ложи и таймлайн стола</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/menu.png" alt="Авторское меню с фото блюд" width="100%" />
      <br /><sub><b>Авторское меню (BYN)</b> — 14 фото блюд, мультифильтр по тегам и корзина предзаказа</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/receipt_qr.png" alt="Гостевой пречек с QR-кодом ISO/IEC 18004" width="100%" />
      <br /><sub><b>Пречек и электронный QR-пропуск</b> — ISO/IEC 18004, экспорт TXT / CSV / HTML, посадка через Ctrl+K</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/analytics.png" alt="Аналитика загрузки и выручки" width="100%" />
      <br /><sub><b>Аналитика и отзывы</b> — почасовая загрузка, выручка по зонам (1 / 7 / 30 дней) и CRM-отзывы</sub>
    </td>
  </tr>
</table>

---

## Ключевые возможности

### 1. Интерактивная 2D-карта зала и шахматка смены (`Gantt`)
- **Изотропный 2D-чертёж зала (`16:10`)** с 5 зонами: *Панорамные окна*, *Остеклённая терраса*, *Основной зал и тихая ниша*, *Контактный бар у входа*, а также две раздельные приватные ложи *VIP-1 • Камин* и *VIP-2 • Банкет*.
- **Режимы работы карты:** полноэкранный просмотр («Развернуть»), тепловая карта выручки по столам, живая лента событий смены и визуальный конструктор расстановки столов (Drag & Drop по сетке для управляющего).
- **Шахматка дня (`DayGanttView`)** с шагом **30 минут**, переносом и изменением длительности броней мышью и поддержкой ночных смен после `00:00 (+1)`.

### 2. Журнал бронирований, лист ожидания и CRM-база гостей
- Полный жизненный цикл визита (`Ожидает` → `Подтверждена` → `Гости за столом` → `Завершена` / `Отменена` / `Неявка`), быстрая посадка с улицы (`Walk-in`), отмена случайного удаления (`Undo`) и **лист ожидания (`Waitlist`)** с подбором освободившегося стола.
- **CRM-профили гостей** с автоматической нормализацией телефонов, историей визитов, тегами `VIP` / `Чёрный список`, счётчиком неявок (`No-show`) и автоматическим детектором аллергий в карточке стола.
- **Электронный пречек с QR-кодом:** генерация сканируемого пропуска **ISO/IEC 18004**, экспорт чека в `TXT / CSV / HTML` и мгновенная посадка гостя по QR-коду через глобальный поиск `Ctrl+K`.

### 3. Авторское меню, дозаказ и умный подбор
- Каталог меню с **14 встроенными фотографиями блюд** и редактором с загрузкой собственных изображений (`DishImageProvider`), мультифильтрацией по нескольким диетическим тегам (`#хит шефа`, `#вегетарианское`, `#без глютена`, `#морепродукты` и др.) и фильтром максимальной цены.
- Редактор предзаказа и **дозаказ блюд** как для подтверждённых броней, так и для уже сидящих гостей (`Walk-in`) с автоматическим пересчётом чека и скидки `-5%` за онлайн-предзаказ.
- **Умные рекомендации:** пятифакторный скоринг столов (до 99%) по размеру компании, зоне, рейтингу и отзывам, а также «Гастрономический сомелье» для подбора сета блюд по курсам под бюджет и диету.

### 4. Безопасность, аналитика и отказоустойчивость
- **Ролевой доступ (`RBAC`):** разделение прав **Управляющего** и **Хостес**, выбор профиля на экране блокировки, PIN-код 4–8 цифр (`PBKDF2-HMAC-SHA256`, 100 000 итераций + уникальная соль) и прогрессивная блокировка при переборе (`30с / 60с / 120с`).
- **Аналитика за 1 / 7 / 30 дней:** KPI-панель, векторные графики почасовой загрузки (`BarChart`) и структуры выручки по зонам (`DonutChart`), экспорт отчётов (`TXT / CSV / HTML`), рейтинги и ответы управляющего на отзывы.
- **Надёжное хранение данных:** SQLite 3 в режиме `WAL` + транзакции `BEGIN IMMEDIATE`, версионные миграции схемы (`v1 → v3`), журнал аудита персонала, автоматическая ротация и ручное горячее резервное копирование (`VACUUM INTO`) с валидацией `PRAGMA integrity_check` перед восстановлением.
- Две темы оформления (**«Вечер»** и **«День»**) и полноценный безрамочный полноэкранный режим (`F11`) с корректным скрытием панели задач Windows 11.

---

## Инженерные решения и архитектура

Кодовая база (~31 000 строк, 84 файла исходного кода) разделена на три независимых слоя в стиле **Clean / Hexagonal Architecture**:

| Слой / модуль | Назначение и ключевые технические решения |
|---|---|
| **`olkha_core`** *(C++20, без UI и SQL)* | Доменные модели (`Entities`, `Enums`), точная арифметика денег `Money` на `qint64` (в копейках, без ошибок `double`), `Result<T>` вместо неконтролируемых исключений, `TimeRange` с поддержкой полуночного перехода (`> 1440 мин`), интерфейсы портов (`IRepositories`), сервисы расписания, ценообразования, скоринга и аналитики. |
| **`QrCode`** *(C++20, zero-dependency)* | Собственная реализация стандарта **ISO/IEC 18004** (версии 1–10, Byte-режим, уровень коррекции ошибок `M`, генерация кода Рида — Соломона в поле Галуа `GF(256)`, выбор оптимальной маски по 4 штрафным правилам). Покрыта автотестом структурного декодирования. |
| **`olkha_data`** *(SQLite 3 / `QtSql`)* | 15 реляционных таблиц в 3НФ (`PRAGMA foreign_keys = ON`, `WAL`), RAII-обёртка транзакций (`BEGIN IMMEDIATE`), идемпотентные миграции `001` → `003` и демо-сид из встроенных `.qrc`, типобезопасный маппинг `SqlRow`, `PBKDF2-HMAC-SHA256`, `VACUUM INTO` и `PRAGMA integrity_check`. |
| **`olkha_app` + `Olkha.UI`** *(Qt 6.8 Quick / QML)* | Реактивный фасад `AppController`, **14 моделей** `QAbstractListModel`, кастомный `QQuickImageProvider` (`DishImageProvider`), 15 переиспользуемых UI-компонентов (включая `BarChart`, `DonutChart`, `OCalendarPopup`, `OSpinBox`, `OToolTip`), нативный Win32 `ITaskbarList2::MarkFullscreenWindow` для `F11`. |
| **Тестирование и CI/CD** | **4 набора автотестов** (`tst_core`, `tst_data`, `tst_app`, `tst_qml` — 37 тестовых сценариев / 45 проверок Qt Test), автоматическая сборка MSVC Release + CTest + Inno Setup 6 (`Setup.exe` & `Portable.zip`) и публикация GitHub Release по тегу `v*`. |

### Структура репозитория

```text
restaurant_booking/
├── CMakeLists.txt                  # Корневая сборка (C++20, Qt 6.5+, Win32 icon & manifest)
├── CMakePresets.json               # Пресеты (mingw-debug, mingw-release, ci-release)
├── cmake/Deploy.cmake              # Развёртывание QML-модулей и портативного пакета
├── installer/olkha_setup.iss       # Скрипт установщика Inno Setup 6 (без прав администратора)
├── .github/workflows/              # CI/CD: сборка MSVC Release, CTest, Setup.exe, Portable.zip
├── resources/                      # Иконка приложения (.svg / .png / .ico), app.rc, .qrc
├── src/
│   ├── main.cpp                    # Инициализация БД, ротация бэкапов, Win11 F11, запуск QML
│   ├── core/
│   │   ├── domain/                 # Result, Money, TimeRange, QrCode (ISO 18004), Entities
│   │   ├── ports/                  # IRepositories (чистые интерфейсы)
│   │   └── services/               # DaySchedule, Pricing, Reservation, Recommendation, Analytics
│   ├── data/
│   │   ├── Database.{hpp,cpp}      # WAL, RAII-транзакции, PBKDF2, миграции, VACUUM INTO
│   │   ├── SqlRepositories.{hpp,cpp}
│   │   └── sql/                    # 001_schema.sql, 002_v2_features.sql, 003_dish_photos.sql, seed_demo.sql
│   └── app/
│       ├── AppController.{hpp,cpp} # ViewModel-фасад и сценарии для QML
│       ├── Models.{hpp,cpp}        # 14 реактивных QAbstractListModel
│       └── DishImageProvider.{hpp,cpp}
├── qml/Olkha/UI/
│   ├── Main.qml, AppShell.qml      # Оболочка, навигация, KPI-панель, глобальный поиск Ctrl+K
│   ├── theme/Theme.qml             # Токены тем «Вечер» / «День», типографика
│   ├── assets/dishes/              # 14 встроенных фотографий блюд
│   ├── components/                 # 15 UI-компонентов (графики, календарь, спинбокс, тултипы)
│   ├── floor/                      # FloorPlan (16:10), DayGanttView, TableCard, TableTimeline
│   ├── dialogs/                    # 8 диалогов: PinLockScreen, ReceiptDialog, PreorderEditor и др.
│   └── pages/                      # 7 экранов: Зал, Запись, Подбор, Меню, Гости, Аналитика, Настройки
├── tests/                          # tst_core, tst_data, tst_app, tst_qml (CTest / Qt Test)
└── tools/snapshot/                 # Утилита offscreen-рендера экранов интерфейса
```

---

## Быстрый старт (Windows x64)

Готовые сборки доступны на странице [**GitHub Releases**](https://github.com/pushakovroman/restaurant_booking/releases/latest):

1. **Установщик Windows (`OlkhaBooking-v1.0.0-Windows-x64-Setup.exe`)** — стандартный мастер установки с ярлыками на Рабочем столе и в меню «Пуск». Не требует прав администратора; пользовательская база данных хранится в `%APPDATA%\OlkhaMinsk\OlkhaBooking\olkha.db`.
2. **Портативная версия (`OlkhaBooking-v1.0.0-Windows-x64-Portable.zip`)** — распакуйте архив и запустите `OlkhaBooking.exe`. Благодаря папке `data/` рядом с `.exe` база и резервные копии хранятся локально в `data\olkha.db`.

### Демонстрационные PIN-коды
При первом запуске база автоматически инициализируется реалистичным демо-набором данных (столы, 14 блюд с фото, гости, брони, отзывы):
- **Управляющий (`Максим В.`):** `0000` *(полный доступ: конструктор зала, меню, аналитика, аудит, бэкапы, смена PIN)*
- **Хостес (`Анна К.`):** `1111` *(операционная работа смены: карта, брони, посадка, лист ожидания, предзаказы)*

---

## Сборка из исходников и тесты

### Требования
- **CMake** ≥ 3.21
- **Компилятор C++20** (MSVC 2022 или MinGW-w64 GCC 13+)
- **Qt 6.8** (`Core`, `Gui`, `Qml`, `Quick`, `QuickControls2`, `Sql`, `Svg`, `Test`, `ShaderTools`, `ImageFormats`)

### Вариант 1: MinGW + Ninja (через `CMakePresets.json`)
```powershell
cmake --preset mingw-debug
cmake --build --preset mingw-debug
ctest --preset mingw-debug --output-on-failure
```

Сборка портативной Release-версии:
```powershell
cmake --preset mingw-release
cmake --build --preset mingw-release
cmake --install build/mingw-release
```

### Вариант 2: MSVC 2022 (как в GitHub Actions CI)
```powershell
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

---

## Лицензия

Проект распространяется под лицензией **MIT** — подробности в файле [LICENSE](LICENSE).
