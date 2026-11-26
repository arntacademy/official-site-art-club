# ARNT Academy — arntacademy.ru

Сайт онлайн-академии английского языка Арины Ткачевой. Английский изучается через
психологию, науку, искусство и культуру: одна тема в месяц, новая подтема каждую неделю, уровень от B1.

Репозиторий: https://github.com/arntacademy/official-site-art-club (ветка `main`).

Документация для разработчиков и AI-агентов:

| Файл | О чём |
|---|---|
| [AGENTS.md](AGENTS.md) | Правила работы с проектом, дизайн-система, ограничения, принятые решения |
| [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) | Концепция академии, бизнес-логика, сценарии пользователей |
| [ROADMAP.md](ROADMAP.md) | Что сделано, что не доделано, планы |
| [.env.example](.env.example) | Переменные окружения (сейчас ни одна не нужна) |

## Технологии

- Чистые HTML + CSS + JavaScript (ES2020), **без фреймворков, без сборки, без npm-зависимостей**.
- Одностраничное приложение с hash-роутером (`#/privacy`, `#/programme/anchoring-bias` и т. д.).
- Весь контент хранится в одном файле данных `js/data.js`, страницы строятся из него в `js/app.js`.
- Шрифты (Cormorant Garamond, Jost, Raleway) хранятся локально в `assets/fonts/`.
- Озвучка английского текста — встроенный в браузер Web Speech API (`speechSynthesis`), без внешних сервисов.
- Никаких внешних скриптов, аналитики и CDN: Content-Security-Policy разрешает только собственный домен.
- Хостинг: обычный статический хостинг на Apache (`.htaccess`). Для Netlify / Cloudflare Pages есть `_headers`.

## Архитектура

```
index.html        Каркас: <header>, <main id="app">, <footer>, баннер cookie, модальное окно перехода
  └─ js/data.js   window.ARNT = { legal, images, programmes, lessons, plans, reviews, founder, ... }
  └─ js/app.js    IIFE: шаблоны страниц (P.*), личный кабинет (C.*), роутер route(), обработчики событий
css/style.css     Дизайн-токены (:root), все компоненты, адаптив (@media max-width: 760px)
css/fonts-cyr.css Кириллица и курсив фирменных шрифтов
```

Как работает `js/app.js`:

1. `route()` читает `location.hash`, выбирает функцию страницы из объекта `P` (публичные страницы) или `C`
   (личный кабинет) и вставляет готовый HTML в `#app`.
2. Шаблоны — строки в обратных кавычках. Любой текст, который может прийти от пользователя, проходит через `esc()`.
3. Все клики обрабатываются одним делегированным обработчиком `document.addEventListener('click', ...)`
   по `data-*`-атрибутам (`data-needs-consent`, `data-cookie`, `data-rev`, `data-complete` и др.).
4. Анимации появления: класс `.reveal` + `IntersectionObserver`.
5. Хранилище браузера: `localStorage` (ключи с префиксом `arnt_`) и `sessionStorage` (`arnt_consent`).

### Маршруты

| Адрес | Страница |
|---|---|
| `#/` | Главная |
| `#/formats` | Главная с прокруткой к блоку «Выберите свой формат» |
| `#/programme`, `#/programme/<slug недели>` | Программа месяца и страница недели |
| `#/trial` | Бесплатный пробный урок на сайте (в меню вместо него ссылка на ProgressMe) |
| `#/format` | Как проходит обучение |
| `#/founder` | Основательница |
| `#/membership` | Форматы обучения (отдельная страница) |
| `#/philosophy`, `#/faculties` | Философия, факультеты (ссылки в подвале) |
| `#/privacy`, `#/cookies`, `#/legal` | Юридические документы |
| `#/editions`, `#/journal` | ARNT Editions и ARNT Journal — есть, но ссылки скрыты |
| `#/login`, `#/register`, `#/cabinet/...` | Личный кабинет — выключен (`accountsEnabled: false`), редирект на главную |
| всё остальное | 404 |

## Структура файлов

```
arnt-site/
├── index.html            единственная HTML-страница, мета-теги, OG, JSON-LD, CSP
├── css/
│   ├── style.css         все стили и дизайн-токены
│   └── fonts-cyr.css     @font-face для кириллицы и курсива
├── js/
│   ├── data.js           ВЕСЬ контент сайта
│   └── app.js            роутер, шаблоны, логика
├── assets/
│   ├── fonts/            woff2-файлы шрифтов
│   └── img/              фото фонов, логотипы, og-image.jpg
│       ├── founder/      коллаж основательницы (1–6.jpg)
│       └── reviews/      фото авторов отзывов
├── .htaccess             HTTPS, без www, заголовки безопасности, редиректы со старого сайта
├── _headers              те же заголовки для Netlify / Cloudflare Pages
├── robots.txt, sitemap.xml
├── README.md, AGENTS.md, PROJECT_CONTEXT.md, ROADMAP.md
├── .env.example          переменные окружения (сейчас не используются)
└── .gitignore
```

## Где что менять — всё в `js/data.js`

| Что | Поле |
|---|---|
| Реквизиты ИП, e-mail, дата редакции документов, версия уведомления о cookie | `legal` |
| Программа месяца, недели, грамматика, картинки недель | `programmes` |
| Уроки личного кабинета (видео, текст, аудио, тест) | `lessons` |
| Форматы, цены и ссылки на Telegram-ботов | `plans` |
| Ссылка на пробный урок (ProgressMe) и контент пробного урока | `trialUrl`, `trial` |
| Навыки «Что вы получите» | `skills` |
| Отзывы учеников | `reviews` + фото в `assets/img/reviews/` |
| Основательница, путь, коллаж | `founder` + фото в `assets/img/founder/` |
| Изображения | `images` + файлы в `assets/img/` |
| Факультеты, AI-менторы, книги, статьи | `faculties`, `mentors`, `books`, `articles` |

Новая неделя / программа / урок / отзыв добавляется одним объектом в нужный массив —
страницы строятся автоматически.

## Запуск локально

Сборка не нужна. Достаточно любого статического сервера:

```bash
cd arnt-site
python3 -m http.server 8000
# открыть http://localhost:8000
```

Можно открыть `index.html` двойным щелчком, но тогда браузер может ограничить `localStorage`
и шрифты — для проверки лучше сервер.

Быстрая проверка синтаксиса после правок:

```bash
node --check js/app.js && node --check js/data.js
```

## Публикация на arntacademy.ru

1. В панели хостинга (Timeweb / REG.RU / Beget) откройте корневую папку сайта (обычно `public_html`).
2. Удалите файлы прошлой версии сайта.
3. Загрузите **только файлы сайта**: `index.html`, `css/`, `js/`, `assets/`, `.htaccess`, `robots.txt`, `sitemap.xml`.
   Не загружайте `.git`, `*.md`, `_headers`, `.env.example`, `.gitignore`
   (на Apache `.htaccess` всё равно закрывает к ним доступ).
4. Проверьте, что включён SSL-сертификат (https).
5. После значимых изменений обновите `<lastmod>` в `sitemap.xml` и отправьте
   `https://arntacademy.ru/sitemap.xml` в Яндекс Вебмастере.

`.htaccess` включает HTTPS, убирает www, ставит заголовки безопасности и
перенаправляет адреса старого сайта (`/ielts`, `/about`, `/privacy` и др.) на новые разделы.

## Работа с Git

```bash
git pull
# правки
git add -A && git commit -m "Коротко, что изменено"
git push
```

Push идёт по SSH (`git@github.com:arntacademy/official-site-art-club.git`).

## Юридическое

- Политика обработки ПДн (редакция от 26.11.2026), уведомление о cookie, сведения о продавце — `#/privacy`, `#/cookies`, `#/legal`.
- Перед переходом в Telegram-бот или на ProgressMe посетитель отмечает, что ознакомился с Политикой.
- Сервисы веб-аналитики не подключены. Если их добавить, нужно вернуть согласие на аналитику, обновить Политику,
  уведомление о cookie, CSP (в трёх местах) и поднять `legal.cookieNoticeVersion`.
- Шрифты хранятся локально — без запросов к Google.

## Выключено до готовности

- Вход, регистрация и личный кабинет: `accountsEnabled: false` в `js/data.js` (для настоящей работы нужен сервер).
- Разделы ARNT Editions и ARNT Journal: страницы есть, ссылки на них скрыты.
