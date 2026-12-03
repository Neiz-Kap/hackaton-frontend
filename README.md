# Call-Center Wellbeing Platform: Frontend

Web platform for call centers that helps operators manage work-related stress, built during a hackathon.
Supervisors see how employees are doing across sessions; employees get stress-relief techniques and tests.

> The UI is in Russian; code and docs are in English.

## The problem

Call-center work is high-pressure: operators handle emotionally charged calls back to back, and burnout is common.
Supervisors rarely see stress building up until it affects performance or turnover.

## The solution

A role-based dashboard that combines work sessions with stress monitoring and countermeasures:

- onboarding flow (registration steps, organisation selection) and authentication;
- employee and work-session management for supervisors;
- per-employee stress views with audio, video and test results;
- room / call views for live sessions;
- a test playground and a personal cabinet for employees;
- light and dark themes.

## Key decisions

- **Client-side state split by concern.** Server data through TanStack Query hooks (`src/hooks/api`), local state
  in small Zustand stores (`src/stores`).
- **Typed API layer.** One module per backend resource (`src/lib/api`: employee, organization, stress) behind typed
  hooks.
- **Route-based code splitting.** Pages are loaded lazily through React Router 7 (`src/lib/router`); protected
  routes are wrapped in a `ProtectedRoute` guard.
- **Validated forms.** `react-hook-form` with Zod schemas, including the multi-step registration.
- **Configuration through the environment.** Backend URLs come from `VITE_*` variables; no secrets in the repository.
- **Component foundation.** shadcn/ui on Radix primitives with Tailwind CSS.

## Stack

React 18 · TypeScript · Vite · React Router 7 · TanStack Query / Table · Zustand · react-hook-form · Zod ·
Tailwind CSS · shadcn/ui (Radix) · Recharts · Framer Motion

## Quick start

Requires Node.js 18+ and pnpm.

```sh
pnpm install
cp .env.example .env    # fill in the backend URLs
pnpm dev                # Vite dev server
```

| Variable | Purpose |
|---|---|
| `VITE_BACKEND_URL` | Main backend API |
| `VITE_AUDIO_BACKEND_URL` | Audio analysis service |
| `VITE_VIDEO_BACKEND_URL` | Video analysis service |

```sh
pnpm build      # type-check and production build
pnpm lint       # ESLint
```

## Project layout

| Path | Contents |
|---|---|
| `src/pages/` | `guest/` (login, registration) and `auth/` (dashboard pages) |
| `src/components/` | `dashboard/` feature components, `ui/` shadcn primitives |
| `src/lib/` | API clients, router, constants, types |
| `src/stores/`, `src/hooks/` | Zustand stores and data hooks |
