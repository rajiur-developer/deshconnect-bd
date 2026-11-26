# DeshConnect — Bangladesh Community & Information Platform

DeshConnect is a modular Next.js (App Router) + TypeScript platform that brings tourism, education,
healthcare, businesses, government services, blood donation, news and community participation into one
searchable website, organised from **division → district → upazila**.

This project implements the full route inventory, shared UI, authentication, account tools, moderation
and administration described in the project requirements document.

---

## Tech stack

| Concern | Choice |
| --- | --- |
| Framework | Next.js 15 (App Router, React 19) |
| Language | TypeScript (strict) |
| Styling | Tailwind CSS v4 |
| Validation | Zod |
| Authentication | Supabase Auth (email/password, email verification, Google OAuth) |
| Application data | Supabase PostgreSQL with Row Level Security (RLS) |
| Public directory content | Existing local content/data services |
| Tests | Vitest |

---

## Getting started

```bash
npm install          # or: node node_modules/next/dist/bin/next ...
cp .env.example .env.local
npm run dev
```

Open <http://localhost:3000>.

### Scripts

| Script | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Production build |
| `npm start` | Start the production server |
| `npm run typecheck` | `tsc --noEmit` |
| `npm test` | Run the Vitest suite |

> On Windows PowerShell, `npm.ps1` may be blocked by execution policy. Use `npm.cmd` or run Node
> directly, e.g. `node node_modules/next/dist/bin/next dev`.

---

Accounts are created and authenticated through Supabase Auth from `/register`. The application data layer uses Supabase PostgreSQL.

---

## Environment variables

See [`.env.example`](.env.example). Configure the following variables in `.env.local`:

- `NEXT_PUBLIC_SITE_URL` — canonical site URL.
- `NEXT_PUBLIC_APP_URL` — app origin used for Supabase email and OAuth callback URLs.
- `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` — Supabase project URL and publishable key. The legacy `NEXT_PUBLIC_SUPABASE_ANON_KEY` variable name is also supported by the client.
- `AUTH_SECRET` — signs the local session cookie. Required outside development and must be at least 32 characters; the app throws at runtime without it. Generate with `openssl rand -base64 48`.
- `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` — enables embedded maps; without it the map falls back to an
  external Google Maps link.
- Optional Cloudflare R2 public-media settings: `NEXT_PUBLIC_R2_PUBLIC_URL`,
  `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, and
  `R2_BUCKET_NAME`. `R2_ENDPOINT` is optional and defaults to the account's R2 endpoint.
  Public profile, community, news and admin directory images use R2 when configured; otherwise uploads use Supabase Storage. Existing legacy InsForge image URLs remain supported for display while old records are being migrated.
- Optional Upstash Redis settings: `UPSTASH_REDIS_REST_URL` and
  `UPSTASH_REDIS_REST_TOKEN`. When configured, application rate limits are shared
  across serverless instances and public location lists are cached for ten minutes.
  If Redis is unavailable or not configured, the app falls back to its in-process limiter
  and direct database reads.
- R2 bucket CORS must allow your production site origin and localhost development
  origin, the `PUT` method, and the `Content-Type` and `Cache-Control` request
  headers. Connect the bucket to a Cloudflare custom domain and set that URL as
  `NEXT_PUBLIC_R2_PUBLIC_URL`. A public R2 domain must not be used for private records or chat attachments.
- Private record attachments and chat media use Supabase Storage and its existing user/participant access policies.
- Bengali and English interface text is translated locally using the manually maintained dictionary in `src/lib/i18n/bengali.ts`. No external translation service is configured or called. Unknown words and arbitrary user-written content are not automatically translated; add reviewed entries to the dictionary for interface copy. Private message bodies are intentionally excluded.

The language preference is saved in a browser cookie. Admin and moderator accounts always see the
English interface; other users can switch between English and Bengali. Admin content is excluded
from automatic translation. Bengali text uses a locally bundled Noto Sans Bengali font.

---

## Architecture

```
src/
├── app/                 # Route handlers and pages (server components by default)
│   ├── (public routes)  # /, /places, /institutions, /hospitals, /businesses,
│   │                    # /government-services, /blood-donation, /community, /news,
│   │                    # /divisions, /districts, /search, /about, /contact, …
│   ├── login|register|…  # Authentication routes
│   ├── dashboard|profile|my-*  # Signed-in account routes
│   ├── admin/           # Protected administration panel
│   └── api/locations    # Dependent-select data
├── components/
│   ├── ui/              # Design primitives (Button, Input, Badge, Pagination, …)
│   ├── layout/          # Header, Footer, PageHeader, AccountShell, …
│   ├── cards/           # PlaceCard, InstitutionCard, NewsCard, …
│   ├── search/          # DirectoryFilters (composable filters), HeroSearch
│   ├── blood|community|places|… # Feature-specific components
├── features/            # Server actions per feature (auth, community, blood, admin, …)
├── services/            # Data-access layer (one module per domain)
├── lib/
│   ├── auth/            # password hashing, sessions, permissions, current user
│   ├── db/              # file-backed store
│   ├── validation/      # Zod schemas
│   ├── security/        # rate limiting + input sanitising
│   ├── seo/ query/      # query helpers, metadata
│   └── utils.ts constants.ts
├── config/              # Site config, navigation, permissions
├── data/                # Static seed data + seeder
├── types/               # Shared TypeScript types
└── public/              # Static images, icons, manifest
```

### Key design rules

- **Server Components by default.** `"use client"` is used only for components that need state,
  effects or browser APIs.
- **Data access lives in `services/`**, never inside presentational components.
- **Server actions** (`features/*/actions.ts`, marked `"use server"`) perform all mutations and
  enforce permissions before touching the store.
- **Filters are composable**: keyword, division, district, upazila, category and sort combine, and
  "All" is simply an absent filter.
- **Donor privacy**: only donors who consented to being listed appear publicly, and contact values
  are released only to an approved requester via a server action.

---

## Data model

The store (`src/types/admin.ts` → `Database`) contains users, locations (division/district/upazila/
union), places, institutions, businesses, government services, news, reviews, posts, comments,
reports, connections, conversations, messages, notifications, donors, blood requests, saved items,
audit logs, corrections and platform settings.

In local mode the store lives at `.data/db.json` (git-ignored) and is seeded on first run from
`src/data`. It is never committed.

---

## Testing

```bash
npm test
```

Tests cover the utilities, composable query filters, role-based permissions and the seed dataset.

---

## SEO & accessibility

- Per-route `metadata`, `generateMetadata` for dynamic pages, canonical URLs and Open Graph tags.
- `/sitemap.xml` includes public, indexable routes; `/robots.txt` disallows private areas.
- Semantic landmarks, one `<h1>` per page, labelled form controls, keyboard-focusable controls and a
  skip link.

---

## Production checklist

Before deploying, confirm each item:

- [ ] `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` are set in the deployment environment.
- [ ] `AUTH_SECRET` is set to at least 32 characters (a build or page render fails without it).
- [ ] `NEXT_PUBLIC_SITE_URL` and `NEXT_PUBLIC_APP_URL` point at the production origin.
- [ ] The production `/api/auth/callback` URL is configured in Supabase Auth redirect URL settings.
- [ ] Supabase Auth email delivery and Google OAuth provider settings are configured for production.
- [ ] `npm run typecheck`, `npm test` and `npm run build` all pass.

---

## Known pending items (as stated in the brief)

- Realtime messaging is not enabled (conversations and sending work; live updates do not).
- The full account settings workflow is incomplete.
- Existing legacy storage URLs may still be present in old records. Keep `NEXT_PUBLIC_INSFORGE_URL` configured only until those images have been migrated or verified absent.
- Supabase RLS policies must remain enabled and correctly scoped for every user-owned table and storage bucket.

# deshconnect