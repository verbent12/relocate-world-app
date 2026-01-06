## Relocate World — Telegram Mini App & Web App

Relocate World — это помощник по релокации, работающий как **Telegram Mini App** и как обычное **web-приложение**.  
Фронтенд построен на **Next.js (App Router)** с интеграцией **Telegram Web Apps SDK** и **Supabase (PostgreSQL)** для хранения контента.

### Стек

- **Next.js (App Router)** + **TypeScript**
- **Tailwind CSS** + **shadcn/ui**
- **Supabase (PostgreSQL)** как БД
- **Prisma** как ORM (для локальной разработки / миграций)
- **Telegram Web Apps SDK** для Mini App

---

## Локальный запуск

### 1. Установить зависимости

```bash
npm install
```

### 2. Настроить переменные окружения

Создайте файл `.env.local` в корне проекта:

```env
# Подключение к базе данных (локальная разработка / Prisma)
DATABASE_URL="postgresql://user:password@localhost:5432/relocate_world"

# Публичные ключи Supabase (используются только на клиенте)
NEXT_PUBLIC_SUPABASE_URL="https://YOUR-PROJECT-REF.supabase.co"
NEXT_PUBLIC_SUPABASE_ANON_KEY="YOUR_SUPABASE_ANON_PUBLIC_KEY"
```

> **Важно:**  
> - Переменные `NEXT_PUBLIC_*` безопасны для клиента и будут использоваться Supabase JS SDK.  
> - Переменная `DATABASE_URL` используется только на сервере (Prisma / миграции) и **никогда** не импортируется в клиентский код.

### 3. (Опционально) Применить миграции и seed-данные через Prisma

```bash
npm run db:migrate
npm run db:seed
```

Либо для Supabase используйте SQL-файлы из каталога `db/` (подробности в `db/README.md`).

### 4. Запустить dev-сервер

```bash
npm run dev
```

Приложение будет доступно по адресу: `http://localhost:3000`.

---

## Подготовка к деплою на Vercel

Проект уже совместим с **Next.js App Router** и готов к деплою на Vercel.

### 1. GitHub репозиторий

1. Создайте новый репозиторий на GitHub (например, `relocate-world`), **без** начального README / `.gitignore` / license.
2. В локальном проекте (эта папка уже инициализирована как git-репозиторий и содержит initial commit) привяжите remote:

```bash
git remote add origin git@github.com:YOUR_USERNAME/relocate-world.git
git push -u origin main
```

### 2. Создание проекта на Vercel

1. Зайдите на `https://vercel.com` и авторизуйтесь.
2. Нажмите **"Add New" → "Project"**.
3. Выберите GitHub-репозиторий `relocate-world`.
4. Vercel автоматически определит:
   - Framework: **Next.js**
   - Build Command: `npm run build`
   - Output: `.next`

### 3. Переменные окружения на Vercel

В настройках проекта на Vercel добавьте переменные окружения:

- **NEXT_PUBLIC_SUPABASE_URL** — URL проекта Supabase, вида:  
  `https://YOUR-PROJECT-REF.supabase.co`
- **NEXT_PUBLIC_SUPABASE_ANON_KEY** — публичный anon key из настроек Supabase
- **DATABASE_URL** — строка подключения к PostgreSQL (если вы используете Prisma / собственную БД, а не только Supabase JS SDK)

Рекомендуемый формат для Supabase:

```env
NEXT_PUBLIC_SUPABASE_URL="https://YOUR-PROJECT-REF.supabase.co"
NEXT_PUBLIC_SUPABASE_ANON_KEY="YOUR_SUPABASE_ANON_PUBLIC_KEY"
DATABASE_URL="postgresql://postgres:YOUR_PASSWORD@db.YOUR-PROJECT-REF.supabase.co:5432/postgres"
```

> **Важно:**  
> - Никакие **server-only** ключи Supabase (service role key и т.п.) не используются в браузере.  
> - На клиенте используются только `NEXT_PUBLIC_SUPABASE_URL` и `NEXT_PUBLIC_SUPABASE_ANON_KEY`.

### 4. Первый деплой

1. Убедитесь, что все изменения закоммичены и запушены в GitHub (`main` или другая ветка).
2. На Vercel нажмите **"Deploy"**.
3. Дождитесь успешной сборки.

---

## Telegram Mini App режим

Приложение поддерживает работу:

- **внутри Telegram** как WebApp через `window.Telegram.WebApp`;
- **в обычном браузере**, где Telegram SDK недоступен.

Для этого используется защитная проверка:

- доступ к `window.Telegram` выполняется только на клиенте (`typeof window !== "undefined"`),
- при отсутствии Telegram SDK приложение работает в обычном web-режиме (fallback).

Mini App можно привязать к боту через BotFather, указав URL деплоя на Vercel.

---

## Структура проекта

- `src/app` — страницы Next.js (App Router)
- `src/components` — UI-компоненты
- `src/lib` — клиенты и вспомогательные функции (Supabase и др.)
- `src/hooks` — React hooks (например, интеграция с Telegram Web Apps SDK)
- `prisma` — схема БД и seed-скрипт для Prisma
- `db` — SQL-схема и seed-данные для Supabase/PostgreSQL

---

## Проверка перед продом

- Убедитесь, что все env-переменные заданы на Vercel.
- Проверьте, что приложение открывается:
  - по прямой ссылке Vercel;
  - внутри Telegram Mini App (через URL из Vercel).
- Убедитесь, что контент грузится из Supabase / БД, а не из захардкоженных массивов на фронтенде.
