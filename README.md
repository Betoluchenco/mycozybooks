# My Cozy Books · social reading journal

**Live:** [mycozybooks.betoluchenco.es](https://mycozybooks.betoluchenco.es/) · **Portfolio:** [betoluchenco.es/home/en](https://betoluchenco.es/home/en/)

> 🔒 Source code is private. This repository is a case study: what the product does and how it was built.

Multi-user digital reading journal with a full social layer: follow readers, activity feed, notifications, themed clubs, recommendations based on who you follow and a rich profile with a real photo. Reviews with free-text notes and 5 rating scales (stars, heart, flame, drop, crystal), reading challenges (yearly goal, bingo, A-Z challenge, readathon), monthly and yearly summaries with a reading calendar, and an installable PWA. Privacy by design: the full review is never visible to others, only structured activity for your followers.

| | | |
|---|---|---|
| ![Screenshot 1](img/01.webp) | ![Screenshot 2](img/02.webp) | ![Screenshot 3](img/03.webp) |

## Highlights

- **Complete reading journal** — Reviews with auto-saved free notes, 5 rating scales, a bookshelf by status and cover upload.
- **Challenges + streaks** — Yearly goal, reading bingo, A-Z challenge and readathons with sessions. Daily streak calculated from real reading logs.
- **Social layer — 6 subsystems** — Follow readers, a feed derived without a posts table, themed clubs, recommendations and a rich profile.
- **Privacy by design** — The full review is never shown to others — only structured activity for your followers. Verified in production.
- **In-app notifications** — New followers and likes on your activity. Counter computed on page load, no polling.
- **Installable PWA** — Manifest + cache-first Service Worker with offline fallback. Installs like a native mobile app.

## Stack

PHP 8 · MariaDB · PWA · Service Workers · Brevo SMTP · CSRF tokens · DB rate limiting

<details>
<summary><strong>🇪🇸 Español</strong></summary>

Diario de lectura multiusuario con capa social: seguir lectores, feed, clubes, recomendaciones, retos de lectura y rachas. Privacidad por diseño. PWA instalable.

El código es privado: este repositorio es la ficha del proyecto.
</details>

---
Built end to end by [Alberto](https://github.com/Betoluchenco) · [LinkedIn](https://www.linkedin.com/in/betoluchenco/)
