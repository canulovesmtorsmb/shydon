# Тихий Дон · тренажёр ЕГЭ-2026 — публикация на GitHub Pages

Самодостаточный сайт из одного файла `index.html`. Внешних зависимостей нет,
кроме Google Fonts. Прогресс ученика хранится локально в браузере (localStorage),
на сервер ничего не уходит.

## Что лежит в папке

- `index.html` — сам тренажёр (переименован из `ТИХИЙ_ДОН_ЛИЗА.html`, чтобы открывался по корню сайта)
- `.nojekyll` — отключает обработку Jekyll на стороне GitHub (пустой файл)
- `README.md` — этот файл

## Способ 1 — через сайт GitHub (без консоли)

1. Создай репозиторий: github.com → **New repository**. Имя любое, например `tihiy-don`. Сделай его **Public**.
2. На странице репозитория → **Add file → Upload files**. Перетащи `index.html` и `.nojekyll`, нажми **Commit changes**.
   - Если `.nojekyll` не виден в проводнике, включи показ скрытых файлов или просто пропусти его — для одностраничного сайта он не обязателен.
3. **Settings → Pages**. В разделе *Build and deployment*: Source = **Deploy from a branch**, Branch = **main**, папка **/ (root)**. Нажми **Save**.
4. Через 1–2 минуты сайт будет по адресу:
   `https://<твой-логин>.github.io/tihiy-don/`

## Способ 2 — через git (консоль)

```bash
git init
git add index.html .nojekyll README.md
git commit -m "Тренажёр Тихий Дон ЕГЭ-2026"
git branch -M main
git remote add origin https://github.com/<логин>/tihiy-don.git
git push -u origin main
```
Затем шаг 3 из способа 1 (Settings → Pages).

## Рекомендуемые настройки безопасности репозитория

- **Settings → Branches → Add rule** для `main`: ограничить push только собой.
- **Settings → Security**: включить **Dependabot alerts** и **Secret scanning**.
- В код уже добавлены заголовки безопасности (CSP, nosniff, no-referrer) и запрет встройки в iframe — менять ничего не нужно.

## Обновление материала

Залей новый `index.html` поверх старого (Upload files → Commit, или `git push`).
GitHub Pages пересоберёт сайт автоматически за минуту.

## Если нужно закрыть доступ только для учеников

GitHub Pages всегда публичен. Варианты ограничения:
- простой токен в ссылке (минимальная защита);
- перенос на Netlify с парольной защитой;
- приватный репозиторий + GitHub Pages на платном плане.
Скажи, если нужен один из вариантов — добавлю.
