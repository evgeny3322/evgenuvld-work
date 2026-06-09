# Портфолио — Евгений Владимиров

Статический сайт-портфолио (HTML + CSS + JS, без сборки и зависимостей).
Двуязычный (RU/EN), адаптивный, с анимациями и кейсами проектов.

## Структура

```
.
├─ public/                  ← корень сайта (web root, это и деплоится)
│  ├─ index.html            ← страница
│  ├─ robots.txt
│  ├─ 404.html
│  └─ assets/
│     ├─ css/styles.css
│     ├─ js/script.js
│     └─ img/example.png    ← фото
├─ deploy/
│  └─ nginx.conf.example    ← пример конфига nginx
├─ netlify.toml             ← настройки Netlify (publish = public)
├─ vercel.json              ← настройки Vercel (outputDirectory = public)
├─ .gitignore
└─ README.md
```

Важное правило: **публикуется только содержимое папки `public/`**. Всё остальное
(`deploy/`, конфиги, README) — служебное и на сервер попадать не обязано.

## Локальный просмотр

Просто откройте `public/index.html` в браузере — этого достаточно.

Либо поднимите локальный сервер (чтобы пути работали как на проде):

```bash
# Python 3
cd public && python -m http.server 8080

# или Node.js
npx serve public
```

Затем откройте http://localhost:8080

## Деплой

### Netlify
1. Залейте репозиторий на GitHub.
2. В Netlify → New site from Git → выберите репозиторий.
3. Publish directory: `public` (уже задано в `netlify.toml`). Build command — пустой.

### Vercel
1. Import проекта из Git.
2. Framework preset: **Other**. Output Directory: `public` (задано в `vercel.json`).

### GitHub Pages
- Вариант A: положите содержимое `public/` в ветку `gh-pages` (корень).
- Вариант B: настройте Pages на папку `/docs` и переименуйте `public` → `docs`.

### Свой сервер (nginx)
1. Скопируйте папку `public/` на сервер, напр. в `/var/www/portfolio/public`.
2. Возьмите за основу `deploy/nginx.conf.example`, подставьте домен и путь.
3. Подключите HTTPS (например, `certbot --nginx`).

```bash
scp -r public user@server:/var/www/portfolio/public
```

## После привязки домена
- В `public/index.html` замените `og:image` на **абсолютный** URL
  (`https://ваш-домен/assets/img/example.png`) — так превью корректно показывается в соцсетях.
- В `public/robots.txt` укажите реальный адрес `Sitemap:` (или удалите строку).
