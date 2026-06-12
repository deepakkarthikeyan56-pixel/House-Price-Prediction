# PropIntel — House Price Prediction Platform

AI-powered real estate analytics: predict property values, track history, get recommendations, and chat with an AI advisor.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080, via proxy at `/api`)
- `pnpm --filter @workspace/house-price-app run dev` — run the frontend (Vite)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run typecheck:libs` — rebuild lib declarations (run after changing `lib/*`)
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL`, `CLERK_SECRET_KEY`, `CLERK_PUBLISHABLE_KEY`, `VITE_CLERK_PUBLISHABLE_KEY`

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5 + Clerk auth (`@clerk/express`)
- DB: PostgreSQL + Drizzle ORM (3 tables: predictions, chat_messages, properties)
- Frontend: React + Vite + Wouter routing + Clerk React + Recharts
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/db/src/schema/` — DB schema: `predictions.ts`, `chatMessages.ts`, `properties.ts`
- `lib/api-spec/openapi.yaml` — OpenAPI contract (source of truth for API)
- `lib/api-client-react/` — generated React Query hooks (run codegen to update)
- `lib/api-zod/` — generated Zod schemas for request validation
- `artifacts/api-server/src/routes/` — Express route handlers (predictions, recommendations, chat, users, admin)
- `artifacts/api-server/src/lib/` — prediction engine and chatbot logic
- `artifacts/house-price-app/src/pages/` — all frontend pages
- `artifacts/house-price-app/src/App.tsx` — app root with Clerk + Wouter routing

## Architecture decisions

- **WouterRouter wraps ClerkProvider** — `useLocation` must be called inside the router context; `ClerkProviderWithRoutes` component handles this pattern correctly.
- **Pure JS prediction engine** — no Python/ML dependencies; regression model in `lib/prediction-engine.ts` with location premiums and house factor scoring.
- **Rule-based chatbot** — `lib/chatbot.ts` provides intelligent real estate Q&A without external AI APIs.
- **Admin role via Clerk metadata** — admin access gated on `publicMetadata.role === 'admin'` in Clerk session claims; set via Auth pane.
- **Clerk proxy middleware** — active in production only; proxies Clerk Frontend API through the app domain.

## Product

- **Predict**: Enter property specs (area, bedrooms, location, etc.) → get AI-predicted price + confidence score
- **History**: View, filter, and delete past predictions
- **Recommendations**: Get matched property listings based on budget and preferences
- **AI Chat**: Ask real estate questions with context-aware responses
- **Dashboard**: Overview stats and recent activity
- **Admin**: Platform analytics, user management, prediction feed (admin role required)

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- After changing any `lib/*` schema/source, run `pnpm run typecheck:libs` before leaf artifact typechecks, or imports will fail with "no exported member" errors.
- Clerk development-key console warnings are **expected** in dev — do not try to suppress them.
- DB seed data (10 sample properties) was inserted into `properties` table for recommendations to work.
- Admin routes require `publicMetadata.role === "admin"` set on the Clerk user via the Auth pane.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
- See the `clerk-auth` skill for auth configuration and troubleshooting
