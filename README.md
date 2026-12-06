# Amirreza Sedghamiz

**Software Engineer — AI Systems, Backend & Mobile**  
Shiraz, Iran · `amir7007.sed@gmail.com`

Software engineer building **production mobile apps**, **AI/RAG backends**, and **full-stack web systems** across Python/Django, Flutter/Dart, Kotlin/Jetpack Compose, TypeScript/React, and C#/.NET 8.

---

### Production & Private Systems

* **Ekeep** *(Published Production App — Flutter, Dart, Firebase, Sentry, Dio, SQLite/Hive, PWA)* — Cross-platform (Android, iOS, Web/PWA) social and group expense-splitting platform with active users. Built multi-versioned REST repositories, deep-link Google OAuth, Firebase Cloud Messaging, Sentry crash/performance monitoring, Jalali calendar & charts, shared albums, and Excel export.
* **Adton** *(Published Production App — Kotlin, Jetpack Compose, Material 3, Navigation 3, Socket.IO, GitHub Actions)* — Native Android reward-ad and micro-earning app with active users. Implemented coroutine-driven Socket.IO real-time reward verification, Iranian bank/Sheba utilities, multi-store Gradle product flavors (`direct`, `myket`, `bazzar`), JUnit unit tests, and automated R8 release CI.
* **StudyLM / EduLM** *(Full-Stack AI Study Workspace — Django 5, Channels, Celery, PostgreSQL/pgvector, Redis, MinIO | React 19, TypeScript, Zustand, TanStack Query, IndexedDB)* — Unified backend and frontend AI study platform. Built the hybrid `pgvector` + PostgreSQL full-text RAG pipeline with Reciprocal Rank Fusion and CrossEncoder reranking, 4 workload-isolated Celery queues, lock-ordered atomic credit billing with live WebSocket alerts, a two-tier LRU + IndexedDB frontend cache, KaTeX/BiDi math rendering, and a 12-view admin/observability portal.
* **KonkoorMate (RAG & Web-Search Subsystem)** *(C#, .NET 8, SignalR, Qdrant, Ollama, Docker)* — Designed and built the hybrid dense+sparse Qdrant RAG pipeline, `bge-m3` batched ingestion, and 7.5s-timeout dynamic web-search fallback with Polly resilience for real-time SignalR AI tutoring.
* **AI Digital Menu SaaS** *(Django 5.1, DRF, PostgreSQL, Celery, React/TypeScript, Docker)* — Multi-tenant restaurant SaaS with tenant-scoped RBAC, per-restaurant AI token budgets, colloquial Persian budget parsing, and automated tenant-isolation tests.

---

### Selected Open-Source Projects

* **[Voice-Ai-Desktop-Assistant](https://github.com/AmirrezaSedghamiz/Voice-Ai-Desktop-Assistant)** — Offline Windows voice assistant (`faster-whisper`, `llama.cpp`, `piper-tts`) built for 4 GB VRAM GPUs, with OS process/VRAM throttling, allowlisted tool execution, bilingual (EN/FA) SQLite FTS5 memory, `pytest` coverage, and an automated evaluation harness.
* **[Persian-Localization-Tool-For-Flutter](https://github.com/AmirrezaSedghamiz/Persian-Localization-Tool-For-Flutter)** — Dart static AST and data-flow analysis CLI (`package:analyzer`) created to automate localization across large Flutter codebases like Ekeep, extracting hardcoded Persian strings into `.arb` files and safely rewriting Dart source code.
* **[Cluedo-Unity](https://github.com/AmirrezaSedghamiz/Cluedo-Unity)** — First-person 3D time-loop detective game in Unity 6 / C# (`.NET Standard 2.1`) with a pure-C# causal event engine, an 8-criteria procedural mystery solvability validator, and NUnit EditMode tests.
* **[food-reserve](https://github.com/erf04/food-reserve)** — Meal reservation platform (Flutter + Django) where I built the Flutter mobile client and co-developed backend APIs.

---

### Core Stack

* **Backend & AI:** Python, Django, DRF, Channels, Celery, PostgreSQL (`pgvector`), Qdrant, Redis, SQLite (FTS5), `llama.cpp`, `faster-whisper`, `sentence-transformers`, C# / .NET 8, SignalR, EF Core
* **Mobile:** Flutter, Dart (`flutter_bloc`, `flutter_riverpod`, `provider`, `dio`, `package:analyzer`), Kotlin, Jetpack Compose, Navigation 3, Retrofit, Socket.IO
* **Frontend & Infra:** TypeScript, React, Next.js, Tailwind CSS, Docker & Docker Compose, GitHub Actions, Nginx, `pytest`, JUnit, NUnit
