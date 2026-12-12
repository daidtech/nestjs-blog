# NestJS Blog

[![CI](https://github.com/daidtech/nestjs-blog/actions/workflows/ci.yml/badge.svg)](https://github.com/daidtech/nestjs-blog/actions/workflows/ci.yml)
![NestJS 11](https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs)
![Prisma 7](https://img.shields.io/badge/Prisma-7-2D3748?logo=prisma)
![Next.js](https://img.shields.io/badge/Next.js-frontend-000000?logo=nextdotjs)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

A blog platform with a **NestJS + Prisma + PostgreSQL** REST API and a **Next.js + Tailwind** frontend.
I built it to learn NestJS as a Rails developer: modules, DTO validation, Passport JWT guards and Prisma
relations, tested with Jest.

## Highlights

- **JWT auth with Passport.** Register and log in with bcrypt-hashed passwords (`local` strategy), then use 7-day JWTs
  (`jwt` strategy) on protected routes.
- **Strict input validation.** A global `ValidationPipe` uses `whitelist`, `forbidNonWhitelisted` and `transform`, so
  unknown fields are rejected with a `400` and payloads arrive typed as DTOs.
- **Relational data model in Prisma.** It has 7 models: users, posts, categories (many-to-many), tags (with a join
  model), **nested comment replies** (self-relation) and likes. A unique `(postId, userId)` index stops a user liking
  the same post twice.
- **Post listing.** One endpoint handles pagination, full-text `search`, category and tag filters, published state and
  sorting.
- **Tests.** Jest unit tests cover the services and controllers, plus component tests for the frontend. CI runs both.
- **Docker Compose** starts PostgreSQL, the API and Prisma Studio with one command.

## Architecture

```mermaid
flowchart LR
  W["web/ — Next.js + Tailwind<br/>:3001"] -->|REST + JWT| A["src/ — NestJS API<br/>:3000"]
  A --> M["Modules: auth · post · comment · category · tag"]
  M --> P["PrismaService"] --> DB[("PostgreSQL")]
```

```
src/
├── auth/        # register, login, profile — Passport local + JWT strategies, JwtAuthGuard
├── post/        # CRUD, likes, paginated / filtered listing
├── comment/     # nested comments on posts
├── category/    # categories
├── tag/         # tags
├── prisma/      # PrismaService (one shared client)
└── middleware/  # request logger
prisma/          # schema + migrations
web/             # Next.js frontend (posts, categories, tags, profile, bookmarks, admin)
```

## API

| Method | Route | Auth | Description |
|---|---|---|---|
| POST | `/auth/register` | — | Create an account |
| POST | `/auth/login` | — | Get a JWT |
| GET | `/auth/profile` | JWT | Current user |
| GET | `/posts?page&limit&search&categoryId&tagId&published&sortBy&order` | — | List posts |
| GET | `/posts/:id` | — | One post |
| POST | `/posts` | JWT | Create a post |
| PATCH / DELETE | `/posts/:id` | — | Update / delete a post |
| POST | `/posts/:id/like` | JWT | Like a post |
| GET | `/posts/:id/comments` | — | Comments of a post |
| POST | `/posts/:id/comments` | JWT | Comment or reply (`parentId`) |
| DELETE | `/comments/:id` | JWT | Delete a comment |
| GET / POST | `/categories`, `/categories/:id` | — | Categories |
| GET / POST | `/tags` | — | Tags |

Example: create a post

```bash
curl -X POST http://localhost:3000/posts \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"title":"Hello NestJS","excerpt":"First post","content":"...","published":true}'
```

## Run it locally

Requirements: Node 20 (`.nvmrc`), PostgreSQL 16, or Docker.

**With Docker** (PostgreSQL + API + Prisma Studio on :5555):

```bash
cp .env.example .env
docker compose up --build
```

**Without Docker:**

```bash
cp .env.example .env            # set DATABASE_URL and JWT_SECRET
npm install
npx prisma migrate dev          # creates the tables and generates the client
npm run start:dev               # API on http://localhost:3000

cd web && npm install && npm run dev   # frontend on http://localhost:3001
```

The frontend calls `NEXT_PUBLIC_API_URL` (default `http://localhost:3000`).

## Tests

```bash
npx prisma generate && npm test   # API unit tests
npm run test:cov                  # with coverage
cd web && npm test                # frontend component tests
```

## Roadmap — what I would do next

- [ ] Guard `PATCH` / `DELETE /posts/:id` with `JwtAuthGuard` and an **owner-only** check (today anyone can call them),
      with e2e tests for the 401 / 403 paths
- [ ] Replace the default e2e test with Supertest flows against a test database (register → login → post → comment)
- [ ] Clear the ESLint backlog and add `npm run lint` to CI
- [ ] Swagger / OpenAPI docs with `@nestjs/swagger`
- [ ] Deploy the API and the frontend with a live demo link

A longer step-by-step learning log is in [NESTJS_PRACTICE_GUIDE.md](NESTJS_PRACTICE_GUIDE.md).

## License

MIT, © Dai Dinh
