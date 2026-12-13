# Dating App

A web-led dating app monorepo with a NestJS API, a Next.js web client, shared Prisma data and TypeScript contracts, and a SwiftUI iOS client.

## What is included

- A localized web experience in Korean, English, and Japanese, with Korean as the default locale.
- An anonymous relationship quiz and results flow, with optional persona chat.
- Authenticated profile setup, recommendations, likes, matches, and messaging.
- Safety and account features including block, report, preferences, and account deletion.
- A SwiftUI iOS client that uses the same API.

The API serves routes below `/api`. Its generated Swagger documentation is available at `/api/docs` while the API is running.

## Requirements

- Node.js and Corepack.
- pnpm 9.15.4, as specified by the root `package.json`.
- Docker Compose for local PostgreSQL and Redis.
- A valid OpenAI API key for API startup and persona chat.
- Xcode and XcodeGen to generate and open the iOS project.

OAuth providers, photo storage and moderation, push notifications, and App Store purchases require their own provider configuration. No production credentials are included in this repository.

## Run the web app and API locally

Install the workspace dependencies and start the local services from the repository root:

```bash
corepack enable
corepack prepare pnpm@9.15.4 --activate
pnpm install
docker compose up -d postgres redis
```

Set the database URL in the shell used for the following database commands. These credentials match the local-only defaults in `docker-compose.yml`:

```bash
export DATABASE_URL=postgresql://dating:dating_local@localhost:5432/dating_dev
pnpm db:generate
pnpm db:push
pnpm db:seed
```

Start the API in a separate terminal. The current local development entry point uses `ts-node` directly:

```bash
cd apps/api
export DATABASE_URL=postgresql://dating:dating_local@localhost:5432/dating_dev
export REDIS_URL=redis://localhost:6379
export PORT=4000
export CORS_ORIGIN=http://localhost:3001
export JWT_SECRET=replace-with-a-local-secret
export JWT_REFRESH_SECRET=replace-with-another-local-secret
export OPENAI_API_KEY=your-openai-api-key
TS_NODE_TRANSPILE_ONLY=true node -r reflect-metadata -r ts-node/register/transpile-only -r tsconfig-paths/register src/main.ts
```

Start the web client in another terminal:

```bash
cd apps/web
export NEXT_PUBLIC_API_URL=http://localhost:4000
pnpm exec next dev --port 3001
```

Open `http://localhost:3001/ko-KR`. The API documentation is at `http://localhost:4000/api/docs`.

Use your own local secrets and provider credentials. Do not commit them. The database password in Compose is for local development only, not for deployment.

## Main workflows

1. Open the localized landing page and complete the relationship quiz.
2. Review the quiz result and summary. Persona chat uses the configured OpenAI API key.
3. Sign in with a configured identity provider, then complete the profile flow.
4. Explore the feed, like or pass on profiles, and continue in matches and chat.
5. Use profile preferences and the block or report flows for account and safety actions.

Authentication, photo handling, push delivery, and subscription flows depend on their external provider settings. The web quiz and result flow is the simplest starting point for a local walkthrough.

## iOS client

The iOS app targets iOS 17 or later. From the repository root, enter the iOS project directory, generate the Xcode project, then open it in Xcode:

```bash
cd ios
xcodegen generate
open DatingApp.xcodeproj
```

The Debug API client defaults to `http://localhost:4000/api`, which works with an iOS simulator on the same Mac. For a physical device, configure the API client to use a reachable host on your network. The associated domain in the project configuration is a placeholder and must be replaced before a real deployment.

## Workspace commands

From the repository root, the package scripts include:

```bash
pnpm build
pnpm lint
pnpm type-check
```

Database tasks are available as `pnpm db:generate`, `pnpm db:push`, `pnpm db:migrate`, `pnpm db:seed`, and `pnpm db:studio`.