## Hi, I'm Arturo 👋

**Junior backend developer** (Node.js · TypeScript · PostgreSQL) building healthcare software in Madrid. I also build the React side of my own product.

I'm finishing a Higher Vocational Degree in Multiplatform Application Development (dual track) in **March 2027** and I'm **open to junior backend or full-stack roles** from then.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-arturo--orea-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/arturo-orea)
[![Email](https://img.shields.io/badge/Email-aoreaf@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:aoreaf@gmail.com)

---

### 🏥 Now: Backend Developer at Careexpand (dual training, July 2026 – present)

A private **e-prescription platform** in its certification phase, where health data is a special category under the GDPR. Node.js, TypeScript, Express, PostgreSQL, Redis and BullMQ, with merge requests reviewed by a senior developer. 340+ commits across 3 services.

- **Doctor authentication end to end:** email verification, revocable sessions with refresh-token rotation, TOTP two-factor authentication with encrypted secrets, recovery codes and rate limiting.
- **Integration with the medical council registry (CGCOM)** so only licensed doctors can prescribe: RS512-signed tokens, every decision audited, all 5 certification test cases passed.
- **Prescription signing with a digital certificate** (AutoFirma, CAdES), verified on the server.
- **A second service connected through a Redis/BullMQ queue**, with an append-only audit trail of pharmacy actions.
- **Sync of the national medicines catalogue** (42,000+ products) with retries.

The code is private, so my public work is below.

### 🩺 Featured project: Rehabit

An online schedule for physiotherapy clinics that I'm building end to end.

| Repository | What it is | Stack |
|---|---|---|
| [**rehabit-api**](https://github.com/arturooreaf/rehabit-api) [![CI](https://github.com/arturooreaf/rehabit-api/actions/workflows/ci.yml/badge.svg)](https://github.com/arturooreaf/rehabit-api/actions/workflows/ci.yml) | REST API | TypeScript · Express 5 · PostgreSQL · Jest · Docker |
| [**rehabit-app**](https://github.com/arturooreaf/rehabit-app) | Web client | React 19 · TypeScript · Vite · Zustand · zod · Tailwind |

- **Revocable sessions:** a 15-minute JWT plus a refresh token in an `httpOnly` cookie, stored as a SHA-256 hash and rotated on every use. Reusing an old token revokes the session.
- **200 tests** (157 unit, 43 integration against a real PostgreSQL) running in GitHub Actions on every push, plus lint, type checking and a Docker build.
- **Decisions written down** as Architecture Decision Records, so every trade-off can be explained.

### Other projects

| Project | What it is | Stack |
|---|---|---|
| [**gamelog**](https://github.com/arturooreaf/gamelog) | REST API to track a video game collection, with unit-tested domain rules and CI | Java 21 · Spring Boot · JUnit 5 |
| [**CRUD-Practice**](https://github.com/arturooreaf/CRUD-Practice) | Full-stack patient management with schema validation and one-command startup | Express · Prisma · Zod · Next.js · Docker Compose |

### 🛠️ Stack

- **Daily:** TypeScript, Node.js, Express, PostgreSQL / SQL, REST APIs, Jest, Git
- **Also used in production:** Redis, BullMQ, Docker, GitLab CI, OpenAPI
- **Front end:** React, Vite, Zustand, zod, Tailwind CSS
- **Academic:** Java, Spring Boot

### How I work

- **Tests ship with the code**, and they run against a real database in CI.
- **Small pull requests**, one branch per task, [Conventional Commits](https://www.conventionalcommits.org/).
- **Secure by default:** hashed secrets, parameterized queries, rate limiting, no secrets in the code.
- **AI-assisted, never AI-blind:** I use Claude Code and I review and can explain every change I accept.

**Languages:** Spanish (native) · English (B2)
