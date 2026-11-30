[Видео-демо и файлы на сайте](https://neoru-droid.github.io/games/transport-fever-3/) · [Telegram @neoru_droid](https://t.me/neoru_droid) · [Boosty](https://boosty.to/cd_tixo/posts/11cbb1b2-813c-4396-a27d-e9e38ced709a)

# Transport Fever 3 - «Пульт диспетчера», «Все эпохи» и таблица Cheat Engine

Набор для одиночной игры **Transport Fever 3** (проверено на `Build 40444`, Windows / Steam Deck / Linux / macOS):

![Transport Fever 3 - Пульт диспетчера](docs/screenshots/cover_wide.png)

## Скачать

- **Таблица Cheat Engine (`TransportFever3_RU_v1.0.CT`, `TransportFever3-CheatTable-RU-v1.0.zip`)** - открыта сразу в [GitHub Releases v1.0.0](https://github.com/neoru-droid/transport-fever-3-mod-ru/releases/tag/v1.0.0) и [открытом посте на Boosty](https://boosty.to/cd_tixo/posts/66a24f35-468c-4463-a101-c706669d0dee).
- **Полный нативный Lua-пакет (`TransportFever3-Trainer-RU-v1.0.zip`: «Пульт диспетчера» + «Конструктор карты на лету» + «Все эпохи 1850-2050», 0 `.exe` и DLL)** - доступен в 30-дневном раннем доступе на [Boosty](https://boosty.to/cd_tixo/posts/11cbb1b2-813c-4396-a27d-e9e38ced709a) (тариф «Флагманы и всё сразу» `290 ₽/мес` или разовая покупка поста за `290 ₽`) и автоматически откроется в этом релизе **31 декабря 2026**.

## Что внутри

1. **«Пульт диспетчера» (`neoru_tf3_dispatcher_1`)** - нативный Lua + React мод в родной стилистике Urban Games (без `.exe`, DLL и Alt+Tab; работает на Windows, Steam Deck, Linux и macOS):
   - **Казна и компания:** `+1` / `+10` / `+100 млн` и `+1 млрд`, погашение займов, несгораемый минимум, бесплатное строительство, снятие выбросов и разрешений.
   - **Парк и линии:** скорость всего парка `x1..x5`, тихий ход (`0 дБ`), нулевые выбросы, комфорт `x2..x5`, живой список линий с поиском (`е/ё`), перелёт камеры и кабина состава в 1 клик.
   - **Города, заводы и 2-й режим «Конструктор карты на лету»:** рост городов, маркетинг `100%`, заморозка роста для FPS, продуктивность заводов `x1..x10`, апгрейд уровня, защита от закрытия и основание нового города прямо под камерой в текущем сохранении.
   - **Эпоха, небо и камера:** прыжок в любой год (`1850-2050`), скорость симуляции `x1..x16`, стоп-календарь, золотой час и облачность, 5 закладок камеры, 3 пресета (`Комфорт`, `Магнат`, `Сброс`), мини-HUD и масштабы `80% / 100% / 125%`.
2. **«Все эпохи (1850-2050)» (`neoru_tf3_all_eras_1`)** - автономный Lua-мод, открывающий всю технику всех эпох сразу в депо без смены года (заглушки отфильтрованы).
3. **Таблица Cheat Engine (`TransportFever3_RU_v1.0.CT`)** - 5 AOB-скриптов: баланс `+10 000 000 $`, заморозка баланса при тратах, несгораемая казна (`50 000 000 $`), скорость симуляции `x8` и стоп-календарь.

## Скриншоты из игры

![Вкладка Казна и компания: баланс $250 млн, пресет Магнат и мини-HUD справа сверху](docs/screenshots/mod_treasury.png)
![Вкладка Города и заводы + Конструктор карты: живой рост города и основанный Новоград-1](docs/screenshots/mod_world.png)
![Вкладка Эпоха, небо и камера: золотой час 18:45, 2050 год и закладка камеры](docs/screenshots/mod_era.png)
![Автономный мод Все эпохи: техника от 1850 года до современности в депо 1920 года](docs/screenshots/mod_all_eras.png)
![Таблица Cheat Engine на русском поверх Transport Fever 3](docs/screenshots/ce_live.png)

## Установка

- **Нативные моды (Windows / Steam Deck / Linux / macOS):** распакуй папки `neoru_tf3_dispatcher_1` и `neoru_tf3_all_eras_1` из `TransportFever3-Trainer-RU-v1.0.zip` в папку `mods` игры (`<папка Transport Fever 3>/mods/release/` или пользовательскую папку `mods`). В главном меню выбери «Загрузить игру» (или «Новая игра») -> шестерёнка у сейва -> «Добавить модификации» и отметь нужные модули.
- **Удаление модов:** в настройках сохранения («Добавить модификации») сними галочки с `neoru_tf3_*`, загрузи и пересохрани мир, затем удали папки из `mods`.
- **Таблица Cheat Engine:** открой `TransportFever3_RU_v1.0.CT` в Cheat Engine 7.5+, выбери процесс `TransportFever3.exe` (игра должна быть снята с паузы) и отмечай нужные пункты.

## VirusTotal

- [Мод-меню .zip (`0/65`)](https://www.virustotal.com/gui/file/4ce44497c7217cb31331bebf69ee40aec5fd07591c90649bb34736b991384afc)
- [Таблица .CT .zip (`0/64`)](https://www.virustotal.com/gui/file/ad6343c7f4fff0412c2b23fa2f4ea8a84023fc50bffd38ff9c7f305a84682c95)
- [Таблица .CT (`0/59`)](https://www.virustotal.com/gui/file/d01dd81d80578fc5291570f6eabd1dc801818cee5cbb288ec1fcaf07f59d9f45)

## Ссылки

- Страница игры с видео-демо и инструкцией: https://neoru-droid.github.io/games/transport-fever-3/
- Открытый пост с таблицей .CT на Boosty: https://boosty.to/cd_tixo/posts/66a24f35-468c-4463-a101-c706669d0dee
- Полный выпуск на Boosty (ранний доступ 30 дней, тариф «Флагманы и всё сразу» `290 ₽`): https://boosty.to/cd_tixo/posts/11cbb1b2-813c-4396-a27d-e9e38ced709a
- Все переводы и моды с поиском: https://neoru-droid.github.io/
- Telegram (анонсы и фиксы под патчи): https://t.me/neoru_droid
