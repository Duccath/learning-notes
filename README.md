# 🚀 Full-Stack Web App — Learning Notes

My notes from learning to build a web app **from scratch** in 8 weeks.

**Stack:** Angular · Node.js · NestJS · Prisma · PostgreSQL · Traefik · Keycloak · Docker

| | |
|---|---|
| **Start date** | YYYY-MM-DD |
| **Rhythm** | 3 h/day · 5 days/week · 8 weeks (≈ 120 h) |
| **Practice project** | 🔗 [link to project repo](#) — a small task manager with Keycloak login |
| **Status** | 🟡 In progress |

---

## 🎯 Goal

By the end of the 8 weeks, run one app with `docker compose up`:

```mermaid
flowchart LR
    U[Browser] --> T[Traefik<br/>gateway]
    T --> A[Angular<br/>frontend]
    T --> N[NestJS API<br/>+ Prisma]
    T --> K[Keycloak<br/>accounts]
    N --> P[(PostgreSQL)]
    K --> P
```

---

## 📅 Progress

### Week 1 — Web basics (HTML, CSS, JavaScript) · 15 h
- [ ] HTML structure & semantic tags
- [ ] CSS basics, flexbox, grid
- [ ] JavaScript: variables, functions, arrays, objects
- [ ] JavaScript: DOM, events, promises, `async/await`
- 📝 Notes: [`01-web-basics/`](01-web-basics/)

### Week 2 — TypeScript + Git + terminal · 15 h
- [ ] TypeScript: types, interfaces, classes, generics
- [ ] TypeScript: decorators (used everywhere in Angular & NestJS)
- [ ] Git: commit, branch, merge, push, pull request
- [ ] Terminal basics
- 📝 Notes: [`02-typescript-git/`](02-typescript-git/)

### Week 3 — Docker + PostgreSQL · 15 h
- [ ] Docker: images, containers, volumes, networks
- [ ] Dockerfile & Docker Compose
- [ ] SQL: `SELECT`, `INSERT`, `UPDATE`, `DELETE`
- [ ] SQL: relationships, joins, primary / foreign keys
- [ ] Run PostgreSQL in a container
- 📝 Notes: [`03-docker-postgres/`](03-docker-postgres/)

### Weeks 4–5 — Angular · 22 h
- [ ] Components, templates, data binding
- [ ] Control flow (`@if`, `@for`), directives, pipes
- [ ] Services & dependency injection
- [ ] Routing
- [ ] Forms
- [ ] HTTP client & interceptors
- [ ] Signals
- 📝 Notes: [`04-angular/`](04-angular/)

### Weeks 5–6 — Node.js + NestJS · 15 h
- [ ] Modules, controllers, services
- [ ] DTOs & validation (`class-validator`)
- [ ] Pipes, guards, interceptors, exception filters
- [ ] Configuration & environment variables
- 📝 Notes: [`05-nestjs/`](05-nestjs/)

### Week 6 — Prisma · 8 h
- [ ] `schema.prisma`: models & relations
- [ ] Migrations (`prisma migrate dev` / `deploy`)
- [ ] Prisma Client: CRUD queries
- [ ] Seeding test data
- [ ] `PrismaService` inside NestJS
- 📝 Notes: [`06-prisma/`](06-prisma/)

### Week 7 — Keycloak · 15 h
- [ ] Concepts: realm, client, user, role, OpenID Connect, JWT
- [ ] Run Keycloak in Docker
- [ ] Login from Angular (`keycloak-angular`)
- [ ] Protect NestJS routes (JWT validation / roles)
- [ ] Link Keycloak user (`sub`) to a Prisma `User` row
- 📝 Notes: [`07-keycloak/`](07-keycloak/)

### Week 8 — Traefik + integration · 15 h
- [ ] Traefik concepts: entrypoints, routers, services, middlewares
- [ ] Docker labels configuration
- [ ] HTTPS / TLS
- [ ] One `docker-compose.yml` for the whole stack
- [ ] 🎉 Full app running end to end
- 📝 Notes: [`08-traefik/`](08-traefik/)

---

## 📚 Resources

### Web basics
- [MDN — Learn web development](https://developer.mozilla.org/en-US/docs/Learn_web_development) *(free)*
- [javascript.info](https://javascript.info/) *(free)*
- OpenClassrooms beginner HTML/CSS & JavaScript courses *(FR)*

### TypeScript & Git
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) *(free)*
- [Exercism — TypeScript track](https://exercism.org/tracks/typescript) *(free)*

### Docker & PostgreSQL
- [KodeKloud — Docker for the Absolute Beginner](https://kodekloud.com/courses/docker-for-the-absolute-beginner/)
- Dataquest — SQL Fundamentals *(PostgreSQL, interactive)*
- [Udemy — SQL and PostgreSQL: The Complete Developer's Guide](https://www.udemy.com/course/sql-and-postgresql/) *(Stephen Grider)*

### Angular
- [OpenClassrooms — Débutez avec Angular](https://openclassrooms.com/fr/courses/7471261-debutez-avec-angular) *(FR)*
- [OpenClassrooms — Communiquez avec un serveur HTTP grâce à Angular](https://openclassrooms.com/fr/courses/8583021-communiquez-avec-un-serveur-http-grace-a-angular) *(FR)*
- [Udemy — Angular: The Complete Guide](https://www.udemy.com/course/the-complete-guide-to-angular-2/) *(Maximilian Schwarzmüller)*

### NestJS
- [Udemy — NestJS Zero to Hero](https://www.udemy.com/course/nestjs-zero-to-hero) *(Ariel Weinberger — skim the TypeORM parts)*
- [Official NestJS Fundamentals](https://courses.nestjs.com/)
- [NestJS documentation](https://docs.nestjs.com/) *(free)*

### Prisma
- [Prisma docs — NestJS guide](https://www.prisma.io/docs/guides/frameworks/nestjs) *(free — follow this for setup)*
- [NestJS docs — Prisma recipe](https://docs.nestjs.com/recipes/prisma) *(free)*
- [Udemy — The Nest JS Bootcamp](https://www.udemy.com/course/the-nest-js-bootcamp-complete-developer-guide/) *(NestJS + Prisma + Postgres)*
- [Udemy — NestJS & Prisma Backend Masterclass, Part 1](https://www.udemy.com/course/nestjs-prisma-backend-masterclass-part-1/)

### Keycloak
- [Udemy — Keycloak: SSO Course from Zero to Hero](https://www.udemy.com/course/keycloak-sso-course-from-zero-to-hero/)
- [Keycloak documentation](https://www.keycloak.org/documentation) *(free)*
- [nest-keycloak-connect](https://github.com/ferrerojosh/nest-keycloak-connect) *(or Passport JWT + JWKS)*

### Traefik
- [Docker docs — Traefik guide](https://docs.docker.com/guides/traefik/) *(free)*
- [Udemy — Routing with Traefik: Learn Traefik in less than 2 hours](https://www.udemy.com/course/routing-with-traefik-learn-traefik-in-less-than-2-hours/)
- [Udemy — The Complete Traefik Training Course](https://www.udemy.com/course/the-complete-traefik-training-course/) *(2020 — watch for v3 differences)*
- [Traefik documentation](https://doc.traefik.io/traefik/) *(free)*

---

## 🗂️ Repository structure

```
learning-notes/
├── README.md            ← you are here
├── 01-web-basics/
├── 02-typescript-git/
├── 03-docker-postgres/
├── 04-angular/
├── 05-nestjs/
├── 06-prisma/
├── 07-keycloak/
├── 08-traefik/
├── cheatsheets/         ← commands I reuse (git, docker, prisma CLI, nest CLI…)
├── troubleshooting.md   ← errors I hit and how I fixed them
└── journal.md           ← 2–3 lines per day
```

## ✍️ Note-taking rules

1. **Own words** — no copy-pasting course text.
2. **One concept = one file** (e.g. `04-angular/routing.md`).
3. **Every error goes in [`troubleshooting.md`](troubleshooting.md)**: symptom → cause → fix.
4. **Commit every day**, e.g. `notes(prisma): migrations and seeding`.
5. **🔒 Never commit secrets** — no `.env`, passwords or Keycloak client secrets.

---

## ⏱️ Time log

| Week | Topic | Planned | Actual | Feeling (1–5) |
|---|---|---|---|---|
| 1 | Web basics | 15 h | | |
| 2 | TypeScript + Git | 15 h | | |
| 3 | Docker + PostgreSQL | 15 h | | |
| 4 | Angular | 15 h | | |
| 5 | Angular + NestJS | 15 h | | |
| 6 | NestJS + Prisma | 15 h | | |
| 7 | Keycloak | 15 h | | |
| 8 | Traefik + integration | 15 h | | |
| | **Total** | **120 h** | | |
