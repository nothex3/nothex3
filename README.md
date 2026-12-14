<h1 align="center">Hi, I'm Ilya Shutov 👋</h1>

<p align="center">
  Python developer focused on <b>LLM services</b>: API gateways, RAG, schema-validated LLM output.<br/>
  Platform engineer on SimpleOne (ITSM) at ITG. Saint Petersburg · open to remote.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open%20to%20work-Python%20%2F%20LLM-2ea44f?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Location-Saint%20Petersburg%20%7C%20Remote-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/English-B2-orange?style=for-the-badge" />
</p>

## 📌 Projects

| Project | What it does | Stack |
|---|---|---|
| [**model-access-gateway**](https://github.com/nothex3/model-access-gateway) | OpenAI-compatible LLM gateway: API keys with expiry and client binding, RPM/RPD quotas, Idempotency-Key (incl. SSE replay), provider routing with fallback, usage stats, plus a small RAG service. 42 tests | FastAPI, SQLAlchemy, Postgres/pgvector, Docker Compose, GitHub Actions |
| [**itsm-rag-assistant**](https://github.com/nothex3/itsm-rag-assistant) | RAG for ITSM support with source citations and a 25-question eval set. Live run on Groq gpt-oss-20b: retrieval hit rate 1.00, keyword hit rate 0.84, p95 latency ≈ 584 ms. 15 tests | FastAPI, numpy / pgvector, Docker Compose, GitHub Actions |
| [**marketplace-review-ai**](https://github.com/nothex3/marketplace-review-ai) | Classifies marketplace reviews and questions and drafts replies. Pydantic-validated LLM output with retries, idempotent intake. Live smoke on Groq: 3/3 cases, mean latency ≈ 525 ms. 18 tests | FastAPI, Pydantic, SQLAlchemy, Postgres, Docker Compose, GitHub Actions |

The three projects fit together: the RAG and review services can use the gateway as their LLM backend. Eval numbers come from small self-made sets (see each README), not from production traffic.

## 🧩 Also

Fullstack: [polza-technical-test](https://github.com/nothex3/polza-technical-test) (Next.js, TypeScript, PostgreSQL, CI), [network-solutions-requests-app](https://github.com/nothex3/network-solutions-requests-app) (React, TypeScript, REST), [saucedemo-playwright](https://github.com/nothex3/saucedemo-playwright) (Playwright e2e).

## 🛠 Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=flat&logo=pydantic&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat&logo=sqlalchemy&logoColor=white" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat&logo=gitlab&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" />
</p>

LLM APIs (OpenAI-compatible, Groq, OpenRouter) · RAG · pgvector · REST · SimpleOne

## 🇷🇺 Коротко по-русски

Python-разработчик, делаю LLM-сервисы: шлюз к моделям (ключи, квоты, идемпотентность), RAG-ассистент с оценкой качества, классификацию отзывов с валидацией ответа модели. Работаю инженером на платформе SimpleOne. Ищу позицию в СПб или удалённо.

## 📫 Contacts

[![Telegram](https://img.shields.io/badge/Telegram-@nothex3-26A5E4?style=flat&logo=telegram&logoColor=white)](https://t.me/nothex3)
[![Email](https://img.shields.io/badge/Email-shutovi03@mail.ru-D14836?style=flat&logo=gmail&logoColor=white)](mailto:shutovi03@mail.ru)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ilya%20Shutov-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ilya-shutov-98b374450/)
