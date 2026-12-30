# Beat Crew — Incredibox-style HTML POC

Оригинальный proof of concept: семь персонажей, drag-and-drop звуков, лупы через Web Audio API, анимация под бит.

## На телефоне

После первого push в `main`:

1. В репозитории: **Settings → Pages → Build and deployment → Source: GitHub Actions** (если ещё не выбрано).
2. Дождись зелёного workflow **Deploy to GitHub Pages** (вкладка Actions).
3. Открой:

   **https://drsemfrankenstein.github.io/beat-crew-poc/**

Нажми **«Включить звук»**, затем **Play**. Иконки перетаскивай на персонажей; потяни персонажа вниз, чтобы убрать дорожку.

Репозиторий public — страницу может открыть любой, у кого есть ссылка.

## Локально

```bash
npx --yes serve -l 4173
```

Звуки синтезируются в браузере; ассеты Incredibox не используются.