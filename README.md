# ☢️ LAST ZONE: S.T.A.L.K.E.R. RP Portal

### 🌍 Language / Язык

*Click on a section below to expand it / Нажмите на секцию ниже, чтобы развернуть её*

<details open>
<summary><strong>[ RU ] РУССКАЯ ВЕРСИЯ — ОБЗОР ПРОЕКТА</strong></summary>

<br>

Атмосферный веб-портал и интерактивный КПК-справочник для ролевого игрового проекта **Last Zone: S.T.A.L.K.E.R. RP** (DayZ). Проект построен по архитектуре **Feature-Sliced Design (FSD)** с акцентом на производительность, кастомные анимации и удобную навигацию.

🔗 **Live Demo:** [Открыть портал Last Zone](https://ostrovskyiv.github.io/STALKER_ROLE_PLAY/)

---

#### 🛠 Технологический стек

* **Core:** Vue 3 (`<script setup>`), TypeScript, Vite
* **Architecture & Routing:** Feature-Sliced Design (FSD), файловый роутинг (`unplugin-vue-router`), Pinia
* **Styling & Media:** Tailwind CSS v4, кастомные keyframe-анимации, оптимизация `.webp` и фоновые `<video>`
* **API & Monitoring:** интеграция с Cloudflare Workers для получения живого статуса игрового сервера

---

#### ✨ Ключевая функциональность

* **Интерактивный КПК-справочник (`/guides`):** база знаний по 7 категориям (мутанты, аномалии с видео-превью, артефакты, группировки, медицина, роли, выброс) с мгновенным поиском и подсветкой совпадений.
* **Терминал подключения:** пошаговый интерактивный гайд для новичков с фоновым видео-шумом и быстрым переходом к модам в Steam.
* **Справочник правил и каталог снаряжения (`/rules`, `/shop`):** удобная фильтрация по разделам, поиск по тексту и адаптивная вёрстка под любые экраны.
* **Live-мониторинг сервера:** виджет отслеживания онлайна, игрового времени и текущей локации через Cloudflare Worker с кэшированием в `Pinia` (10 минут).
* **Оптимизация загрузки:** критическая предзагрузка графики (`img.decode()`) с кастомным прелоадером и отложенная фоновая подгрузка второстепенных ассетов через `import.meta.glob`.

---

#### 📂 Архитектура проекта (FSD)

```text
frontend/src/
├── app/        # Инициализация приложения, глобальные стили и основной layout
├── pages/      # Файловые маршруты (главная, гайды, правила, лор, магазин, розыгрыши)
├── widgets/    # Крупные блоки интерфейса (шапка, КПК-справочник, терминал, секции)
├── features/   # Интерактивные сценарии (пошаговый онбординг)
├── entities/   # Бизнес-сущности и Pinia-сторы (данные гайдов, правил, магазина, статус сервера)
└── shared/     # Переиспользуемые UI-компоненты, утилиты предзагрузки и медиа-ассеты
```

---

#### 🚀 Локальный запуск

```bash
cd frontend
npm install
npm run dev
```

</details>

<details>
<summary><strong>[ US ] ENGLISH VERSION — PROJECT OVERVIEW</strong></summary>

<br>

An atmospheric web portal and interactive PDA encyclopedia built for the **Last Zone: S.T.A.L.K.E.R. RP** (DayZ) roleplay server. Engineered using **Feature-Sliced Design (FSD)** with a strong focus on smooth animations, asset preloading, and responsive UI.

🔗 **Live Demo:** [Open Last Zone Portal](https://ostrovskyiv.github.io/STALKER_ROLE_PLAY/)

---

#### 🛠 Tech Stack

* **Core:** Vue 3 (`<script setup>`), TypeScript, Vite
* **Architecture & Routing:** Feature-Sliced Design (FSD), file-based routing (`unplugin-vue-router`), Pinia
* **Styling & Media:** Tailwind CSS v4, custom CSS animations, `.webp` optimization, and looping `<video>` previews
* **API & Monitoring:** Cloudflare Workers integration for live game server status

---

#### ✨ Key Features

* **Interactive PDA Encyclopedia (`/guides`):** searchable knowledge base across 7 categories (mutants, video-animated anomalies, artifacts, factions, medicine, roles, blowouts) with real-time text highlighting.
* **Step-by-Step Onboarding Terminal:** interactive setup guide for new players with terminal noise video and direct Steam Workshop links.
* **Server Rules & Equipment Catalog (`/rules`, `/shop`):** category filtering, instant search, and adaptive layouts for mobile and desktop.
* **Live Server Monitoring:** real-time player count, in-game time, and map status fetched via Cloudflare Worker with 10-minute `Pinia` caching.
* **Asset Loading Optimization:** critical image decoding (`img.decode()`) paired with a custom preloader and deferred background asset loading via `import.meta.glob`.

---

#### 📂 Project Architecture (FSD)

```text
frontend/src/
├── app/        # App initialization, global styles, and root layout
├── pages/      # File-based routes (home, guides, rules, lore, shop, giveaways)
├── widgets/    # Composite UI blocks (header, PDA viewer, page sections)
├── features/   # Interactive user flows (step-by-step onboarding)
├── entities/   # Domain models and Pinia stores (guides, rules, shop, server status)
└── shared/     # Reusable UI primitives, image preloading helpers, and media assets
```

---

#### 🚀 Local Setup

```bash
cd frontend
npm install
npm run dev
```

</details>
