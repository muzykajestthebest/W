# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Contains the Wvdrukarnia 3D printing company website.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5 (api-server)
- **Database**: PostgreSQL + Drizzle ORM (not used by Wvdrukarnia yet)
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Artifacts

### Wvdrukarnia (`artifacts/wvdrukarnia`)
- **Type**: react-vite
- **Preview path**: `/`
- **Description**: Multi-page website for Wvdrukarnia 3D printing service company
- **Tech**: React + Vite + Tailwind CSS + framer-motion + wouter
- **Language**: Polish (all copy in Polish)
- **Design**: White-first minimalist, black/gray typography, sharp edges (border-radius: 0)

#### Pages
- `/` — Home (landing page with hero, stats, how-it-works, services, audience, products preview, benefits, testimonials)
- `/o-nas` — About (mission, vision, story, values, technology, team)
- `/uslugi` — Services (expandable accordion list: FDM, SLA, CAD, prototyping, serial production, product development support)
- `/oferta` — Offer/Pricing (factors, materials selector, interactive estimator with sliders, file upload UI, process steps)
- `/produkty` — Products (filterable grid, product detail modal)
- `/portfolio` — Portfolio (filterable case studies, project detail modal, testimonials)
- `/kontakt` — Contact (form, business info)

### API Server (`artifacts/api-server`)
- **Type**: api (Express 5)
- **Preview path**: `/api`
- **Description**: Shared backend — currently only serves health check

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
