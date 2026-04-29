# NextBB - ai-developer-home

## Quick Facts

- **Framework**: Next.js 16.1.6 (App Router, **not** Pages Router)
- **Runtime**: Node.js >=20, pnpm 10+
- **Language**: TypeScript (strict mode)
- **Database**: SQLite via Prisma 7.3.0 (NOT PostgreSQL); D1 adapter in devDependencies for Cloudflare
- **i18n**: next-intl 4.7.0, locale in URL path `[locale]`, default `zh`, supports `en`
- **Middleware**: `src/proxy.ts` (NOT `middleware.ts`) — Next.js v16 pattern
- **Images**: `unoptimized: true` in next.config.ts

## Developer Commands

```bash
pnpm dev                                    # next dev
pnpm build                                  # prisma generate && prisma db push --accept-data-loss && tsx prisma/seeds/runner.ts && next build
pnpm build:code                             # prisma generate && next build
pnpm lint                                   # eslint
pnpm prisma:generate                       # prisma generate
pnpm db:push                               # prisma db push
pnpm postinstall                            # pnpm rebuild (auto-runs after install)
```

**Note**: `pnpm build` runs DB migrations and seeds — not suitable for CI/build environments without a live DB.

## Architecture

```
src/
├── app/
│   ├── [locale]/          # i18n routes (zh/en)
│   │   ├── (main)/        # Public pages
│   │   ├── admin/         # Admin dashboard
│   │   ├── api/           # API routes (70+ endpoints)
│   │   └── (auth)/        # Auth pages
│   └── api/auth/          # NextAuth routes
├── components/             # UI (shadcn/ui base, Milkdown editor)
├── hooks/                 # Custom React hooks
├── i18n/                  # next-intl config + messages
├── lib/
│   ├── ai/                # Vercel AI SDK model adapters
│   ├── automation/        # Rule engine (node-cron based)
│   ├── translation/       # AI translation system
│   ├── services/          # Business logic
│   ├── redis/             # ioredis client (use KV on Cloudflare)
│   └── prisma.ts          # Prisma client (SQLite, D1 adapter available)
├── types/
├── proxy.ts               # Middleware (Next.js v16)
└── instrumentation.ts      # Boots automation + translation on server start
```

## Key Conventions

- **DB IDs**: `String` with `cuid()` — NOT `BigInt`
- **Imports**: `@/*` alias → `./src/*`
- **Forms**: React Hook Form + Zod 4 validation
- **Styling**: Tailwind CSS 4 + shadcn/ui (new-york style)
- **State**: SWR for server state, React Hook Form for forms
- **Auth**: Dual system — JWT (`lib/jwt.ts`) + NextAuth v4

## Cloudflare Pages Deployment

Configured in `wrangler.toml`:
- **D1 Database**: `ai-developer-home-db` (ID: `4CF032A1-...`)
- **KV Namespace**: `NEXTBB_KV` (ID: `EF7EFC3D-...`) — replaces Redis
- **Build output**: `.vercel/output/static` (requires `@cloudflare/next-on-pages`)

**Pre-deploy setup** (Cloudflare-specific):
1. Install: `pnpm add @cloudflare/next-on-pages`
2. Wire Prisma D1 adapter in `src/lib/prisma.ts`
3. Replace `ioredis` with KV in `src/lib/redis/index.ts`
4. Replace `node-cron` with Cloudflare Cron Triggers
5. Set `IS_SERVERLESS="true"` and `NODE_TLS_REJECT_UNAUTHORIZED="0"` in Cloudflare env

**Env vars** (from `.env.example`): `JWT_AUTH_SECRET`, `NEXTAUTH_URL`, `NEXT_PUBLIC_APP_URL`, `KV_NAMESPACE`, OAuth keys, AI API keys.

## Dual Deployment

Project supports both Vercel (primary, see `vercel.json` for cron) and Cloudflare Pages. Vercel is the better-tested path — Cloudflare requires the adaptations listed above.
