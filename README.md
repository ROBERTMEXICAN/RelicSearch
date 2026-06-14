# RelicSearch

RelicSearch is an AI memory search tool for founders and small teams.
It helps users upload scattered documents, search them with natural language, and get answers with clear source references.

RelicSearch - это AI-поиск по памяти проекта. Пользователь загружает документы, задает вопросы обычным языком и получает ответы с источниками.

## 1. Product Vision

RelicSearch решает проблему потерянных знаний.

У небольших команд, фаундеров, консультантов и исследователей информация быстро расползается по PDF, заметкам, документам, ссылкам, таблицам и старым файлам. Обычный поиск требует помнить точные слова, но человек чаще помнит смысл.

Цель RelicSearch - превратить разрозненные документы в searchable AI memory.

Основной продуктовый тезис:

```text
Upload your scattered documents. Ask questions in natural language. Get answers with sources.
```

## 2. Target Audience

Первая аудитория:

- solo founders;
- small startup teams;
- consultants;
- researchers;
- students working with many documents;
- agencies managing client knowledge;
- operators who need to retrieve decisions, requirements, and old project context.

Первый фокус для MVP:

```text
Founders and small teams who need to search old project documents, decisions, notes, and research.
```

## 3. Core Problem

Пользователь не может быстро ответить на вопросы:

- где был документ про pricing;
- что команда уже решила по конкретной теме;
- какие требования были у клиента;
- где находится старое исследование;
- какие выводы были в загруженном PDF;
- почему было принято конкретное продуктовое решение;
- какие документы подтверждают ответ.

Главная боль:

```text
Knowledge exists, but it is hard to find, trust, and reuse.
```

## 4. Core Solution

RelicSearch предоставляет:

- загрузку документов;
- извлечение текста;
- разбиение текста на смысловые фрагменты;
- создание embeddings;
- vector search по документам;
- AI-ответ на вопрос пользователя;
- ссылки на источники;
- историю поисков;
- управление документами;
- лимиты использования по тарифу.

Ключевое отличие:

```text
RelicSearch answers with proof.
```

AI должен не только отвечать, но и показывать, из каких документов и фрагментов взята информация.

## 5. MVP Scope

MVP должен доказать одну вещь:

```text
Пользователь может загрузить документы и получить полезный AI-ответ с источниками.
```

### 5.1 MVP Features

- user sign up / login;
- dashboard;
- document upload;
- document list;
- text extraction from uploaded files;
- document chunking;
- embeddings generation;
- vector storage;
- natural language search;
- AI answer generation;
- source snippets;
- search history;
- basic usage limits;
- production deployment.

### 5.2 MVP File Types

Первая версия:

- PDF;
- TXT;
- Markdown;
- pasted text.

Позже:

- DOCX;
- CSV;
- HTML pages;
- Google Drive files;
- Notion pages;
- Slack exports;
- email imports.

### 5.3 MVP Non-Goals

На первом этапе не делаем:

- Slack integration;
- Gmail integration;
- Notion integration;
- team workspaces;
- advanced permissions;
- browser extension;
- mobile app;
- enterprise admin panel;
- custom model training.

## 6. Full Project Roadmap

## Phase 0 - Product Definition

Goal: определить, что именно строим и для кого.

Tasks:

- сформулировать positioning;
- выбрать первую аудиторию;
- описать user journey;
- описать pricing hypothesis;
- определить MVP scope;
- создать README/TZ;
- выбрать финальный tech stack;
- создать GitHub repository.

Deliverables:

- project README;
- product roadmap;
- initial issue backlog;
- technical architecture draft.

Status:

```text
In progress
```

## Phase 1 - Project Foundation

Goal: создать рабочий скелет приложения.

Tasks:

- создать Next.js проект;
- настроить TypeScript;
- настроить ESLint/Prettier;
- подключить GitHub;
- подключить Vercel deployment;
- создать базовый layout;
- создать dashboard shell;
- создать environment variables structure;
- настроить error boundary;
- подготовить базовую структуру папок.

Expected pages:

- `/`;
- `/dashboard`;
- `/documents`;
- `/search`;
- `/settings`.

Deliverables:

- running local app;
- deployed preview on Vercel;
- clean repository structure.

## Phase 2 - Auth and User Model

Goal: подключить регистрацию, логин и модель пользователя.

Tasks:

- подключить Clerk;
- настроить sign up;
- настроить sign in;
- настроить protected routes;
- создать user sync между Clerk и Supabase;
- добавить basic user profile;
- добавить onboarding state.

Data entities:

- users;
- accounts/workspaces later;
- user settings.

Deliverables:

- login/signup flow;
- protected dashboard;
- user record in database.

## Phase 3 - Database and Storage

Goal: подготовить Supabase как основную backend-базу.

Tasks:

- создать Supabase project;
- настроить Postgres schema;
- настроить Supabase client;
- настроить server-side database access;
- настроить storage bucket для документов;
- добавить Row Level Security;
- создать migrations.

Core tables:

- `users`;
- `documents`;
- `document_chunks`;
- `search_queries`;
- `search_results`;
- `subscriptions`;
- `usage_events`.

Deliverables:

- working database schema;
- storage bucket;
- secure access rules.

## Phase 4 - Document Upload

Goal: пользователь может загрузить документ и увидеть его в списке.

Tasks:

- сделать upload UI;
- добавить drag and drop;
- валидировать file type;
- валидировать file size;
- сохранять файл в Supabase Storage;
- создавать record в `documents`;
- показывать upload progress;
- показывать document status.

Document statuses:

- `uploaded`;
- `processing`;
- `indexed`;
- `failed`.

Deliverables:

- upload flow;
- document list;
- document detail page.

## Phase 5 - Text Extraction and Indexing

Goal: превращать документы в searchable knowledge.

Tasks:

- извлекать текст из PDF/TXT/Markdown;
- чистить текст;
- разбивать текст на chunks;
- сохранять chunks;
- генерировать embeddings;
- сохранять vectors;
- обновлять document status;
- логировать ошибки обработки.

Vector DB options:

- MVP option: Supabase pgvector;
- scalable option: Pinecone.

Recommended path:

```text
Start with Supabase pgvector if simplicity is more important.
Use Pinecone if vector search is central from day one.
```

Deliverables:

- indexed documents;
- searchable chunks;
- visible processing status.

## Phase 6 - Search Experience

Goal: пользователь задает вопрос и получает релевантные фрагменты.

Tasks:

- создать search input;
- генерировать embedding для query;
- искать похожие chunks;
- ранжировать results;
- показывать найденные snippets;
- показывать source document;
- сохранять query history.

Deliverables:

- semantic search;
- source snippets;
- search history.

## Phase 7 - AI Answer Generation

Goal: RelicSearch отвечает на вопрос на основе найденных источников.

Tasks:

- собрать context из найденных chunks;
- создать prompt для answer generation;
- потребовать answer with citations;
- показывать confidence/state;
- показывать источники рядом с ответом;
- обрабатывать случай, когда данных недостаточно;
- сохранять answer в историю.

Answer rules:

- do not invent facts;
- answer only from retrieved context;
- cite sources;
- say when information is missing.

Deliverables:

- AI answer with sources;
- useful empty states;
- trusted output.

## Phase 8 - Billing and Usage Limits

Goal: добавить монетизацию и контроль расходов.

Tasks:

- подключить Stripe Checkout;
- создать pricing plans;
- настроить Stripe Customer Portal;
- обработать Stripe webhooks;
- сохранять subscription status;
- добавить monthly usage limits;
- ограничить uploads, storage, searches, AI answers;
- добавить billing page.

Initial pricing hypothesis:

- Free: limited documents and searches;
- Pro: higher limits for individuals;
- Team: shared workspace and higher limits later.

Deliverables:

- paid subscriptions;
- subscription state in database;
- enforced limits.

## Phase 9 - Emails

Goal: отправлять transactional emails.

Tasks:

- подключить Resend;
- настроить domain verification;
- отправлять welcome email;
- отправлять document processing failed email if needed;
- отправлять usage limit notification;
- отправлять billing-related product emails if needed;
- добавить email preferences later.

Deliverables:

- transactional email system;
- verified sending domain.

## Phase 10 - Observability and Analytics

Goal: понимать ошибки и поведение пользователей.

Tasks:

- подключить Sentry;
- отслеживать frontend errors;
- отслеживать API errors;
- добавить release tracking;
- подключить PostHog;
- добавить product events;
- добавить funnel tracking;
- добавить basic session replay if appropriate.

Important events:

- `user_signed_up`;
- `document_uploaded`;
- `document_indexed`;
- `search_performed`;
- `answer_generated`;
- `source_opened`;
- `checkout_started`;
- `subscription_created`.

Deliverables:

- production error tracking;
- product analytics dashboard.

## Phase 11 - Performance and Reliability

Goal: сделать продукт стабильным при росте.

Tasks:

- подключить Upstash Redis;
- добавить rate limits;
- добавить API abuse protection;
- добавить caching for repeated searches if needed;
- добавить background processing queue;
- добавить retry logic;
- добавить file size and token cost controls.

Use cases for Upstash:

- rate limiting;
- AI usage control;
- temporary job state;
- caching;
- queue-like workflows.

Deliverables:

- safer production usage;
- lower risk of unexpected AI costs.

## Phase 12 - Collaboration

Goal: превратить individual product в team product.

Tasks:

- добавить workspaces;
- добавить team invites;
- добавить roles;
- добавить shared document library;
- добавить workspace-level billing;
- добавить activity feed;
- добавить permissions.

Roles:

- owner;
- admin;
- member;
- viewer.

Deliverables:

- team accounts;
- shared search memory.

## Phase 13 - Integrations

Goal: импортировать знания из внешних источников.

Potential integrations:

- Google Drive;
- Notion;
- Slack;
- GitHub;
- Gmail;
- web pages;
- local folder sync later.

Recommended order:

1. Google Drive;
2. Notion;
3. Slack;
4. GitHub;
5. Gmail.

Deliverables:

- connected external sources;
- automatic sync;
- source-level permissions.

## Phase 14 - Advanced AI Features

Goal: сделать RelicSearch не просто поиском, а knowledge assistant.

Features:

- saved searches;
- document summaries;
- automatic topic extraction;
- decision memory;
- timeline of project knowledge;
- duplicate knowledge detection;
- contradiction detection;
- "what changed since last month";
- proactive suggestions;
- answer comparison across sources.

Deliverables:

- AI memory assistant;
- differentiated product value.

## Phase 15 - Launch and Growth

Goal: публично запустить продукт и начать получать пользователей.

Tasks:

- создать landing page;
- написать positioning;
- настроить SEO pages;
- подготовить demo video;
- добавить waitlist/import flow;
- запустить beta;
- собрать feedback;
- настроить onboarding emails;
- запустить Product Hunt/Hacker News/Reddit/indie communities later.

Deliverables:

- public launch;
- first users;
- feedback loop;
- conversion metrics.

## 7. Recommended Tech Stack

Core stack:

- Codex - AI-assisted coding;
- GitHub - version control;
- Next.js - web application framework;
- TypeScript - safer application code;
- Vercel - deployment and hosting;
- Supabase - Postgres, storage, backend data;
- Clerk - authentication and user management;
- Stripe - payments and subscriptions;
- Resend - transactional emails;
- Cloudflare - DNS, CDN, security;
- Namecheap - domain registrar;
- Sentry - error tracking;
- PostHog - product analytics;
- Upstash - Redis, rate limits, caching;
- Pinecone - vector database for semantic search.

## 8. High-Level Architecture

```text
User
  -> Next.js App on Vercel
    -> Clerk for auth
    -> Supabase for database and file storage
    -> Document processor
      -> Text extraction
      -> Chunking
      -> Embeddings
      -> Vector DB
    -> Search API
      -> Vector search
      -> AI answer generation
      -> Source citations
    -> Stripe for billing
    -> Resend for emails
    -> Sentry for errors
    -> PostHog for analytics
    -> Upstash for rate limits/cache
```

## 9. Database Draft

### users

- `id`;
- `clerk_user_id`;
- `email`;
- `name`;
- `created_at`;
- `updated_at`;
- `onboarding_completed_at`.

### documents

- `id`;
- `user_id`;
- `workspace_id`;
- `title`;
- `file_name`;
- `file_type`;
- `file_size`;
- `storage_path`;
- `status`;
- `error_message`;
- `created_at`;
- `updated_at`;
- `indexed_at`.

### document_chunks

- `id`;
- `document_id`;
- `user_id`;
- `chunk_index`;
- `content`;
- `token_count`;
- `metadata`;
- `created_at`.

### search_queries

- `id`;
- `user_id`;
- `workspace_id`;
- `query`;
- `answer`;
- `created_at`.

### search_results

- `id`;
- `search_query_id`;
- `document_id`;
- `chunk_id`;
- `score`;
- `snippet`;
- `created_at`.

### subscriptions

- `id`;
- `user_id`;
- `stripe_customer_id`;
- `stripe_subscription_id`;
- `plan`;
- `status`;
- `current_period_start`;
- `current_period_end`;
- `created_at`;
- `updated_at`.

### usage_events

- `id`;
- `user_id`;
- `event_type`;
- `quantity`;
- `metadata`;
- `created_at`.

## 10. API Routes Draft

Potential routes:

- `POST /api/documents/upload`;
- `GET /api/documents`;
- `GET /api/documents/:id`;
- `DELETE /api/documents/:id`;
- `POST /api/documents/:id/process`;
- `POST /api/search`;
- `GET /api/search/history`;
- `POST /api/stripe/checkout`;
- `POST /api/stripe/webhook`;
- `POST /api/resend/test`;

## 11. UI Pages Draft

### Public

- landing page;
- pricing page;
- sign in;
- sign up.

### App

- dashboard;
- documents;
- document detail;
- search;
- search history;
- billing;
- settings.

## 12. MVP Success Criteria

MVP is successful when:

- user can sign up;
- user can upload at least one document;
- system can extract and index text;
- user can ask a question;
- system returns useful answer;
- answer includes source snippets;
- user can see previous searches;
- app is deployed on production domain;
- errors are tracked;
- basic usage limits exist.

## 13. Risks

Main risks:

- AI answers may hallucinate;
- document parsing can fail;
- embeddings and answer generation can become expensive;
- vector search quality may be weak without good chunking;
- too many integrations too early can slow the project;
- privacy and data security must be handled carefully;
- users may not trust answers without citations.

Mitigation:

- always show sources;
- answer only from retrieved context;
- start with limited file types;
- add usage limits early;
- track errors from day one;
- avoid integrations until core search is useful.

## 14. Initial Build Order

Recommended first implementation order:

1. Create Next.js app.
2. Add basic dashboard UI.
3. Add Clerk auth.
4. Add Supabase database connection.
5. Add documents table and upload UI.
6. Store uploaded documents.
7. Extract text from simple files.
8. Add chunking.
9. Add embeddings.
10. Add vector search.
11. Add AI answer with sources.
12. Add Stripe billing.
13. Add Resend emails.
14. Add Sentry and PostHog.
15. Add Upstash rate limits.

## 15. Open Questions

- Will MVP use Pinecone immediately or start with Supabase pgvector?
- Which model provider will be used for embeddings and answer generation?
- What is the maximum file size for MVP?
- Should the first target audience be founders, researchers, or agencies?
- Should teams/workspaces be included in v1 or postponed?
- What free plan limits should be used?
- Which document type is most important after PDF?

## 16. Current Decision

For the first version:

```text
Build a focused AI document search MVP for founders and small teams.
Start with document upload, semantic search, AI answers, and source citations.
Avoid external integrations until the core experience works well.
```
