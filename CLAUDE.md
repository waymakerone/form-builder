# Custom Form Builder

Build custom forms with drag-and-drop, collect submissions in Commander Tables, and trigger automations — powered by Commander Tables, Connections, and Automations.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + TypeScript + Vite + Tailwind CSS |
| Auth | Clerk (via WaymakerOS) |
| Data | Commander Tables (Supabase PostgreSQL) |
| Drag & Drop | @dnd-kit/core + @dnd-kit/sortable |
| Charts | recharts |
| CSV | Browser-side Blob generation |
| Hosting | Waymaker Host (CX public forms + EX admin/builder) |

## Documentation

| Folder | Contents |
|--------|----------|
| `docs/01-planning/product-requirements/` | PRD — data model, views, integration map |
| `docs/02-working/prompts/active/` | Build prompts — 4 phases with YAML front matter |
| `docs/02-working/sessions/` | Session briefs as you build |
| `docs/03-knowledge/` | Patterns discovered during the build |

## Build Phases

| Phase | Prompt | Status |
|-------|--------|--------|
| 1 — Builder & Schema | `docs/02-working/prompts/active/phase-1-builder-and-schema.md` | todo |
| 2 — Public Renderer | `docs/02-working/prompts/active/phase-2-public-renderer.md` | todo |
| 3 — Webhooks & Automations | `docs/02-working/prompts/active/phase-3-webhooks-and-automations.md` | todo |
| 4 — Analytics & Polish | `docs/02-working/prompts/active/phase-4-analytics-and-polish.md` | todo |

## Data Model (Quick Reference)

```
fb_forms ──< fb_submissions
   │
   └── fields (jsonb array of field definitions)
       └── each field: id, type, label, validation, options, conditional, step
```

- **Form** is the core record — title, slug, status, fields as jsonb, settings, theme, submission count
- **Fields** are stored as an ordered jsonb array on the form — each with type, label, validation rules, and conditional logic
- **Submission** captures one respondent's answers — data as a `{ field_id: value }` map, metadata (IP, user agent, referrer)

## Commander Integration

| Action | Commander Tool | API |
|--------|---------------|-----|
| All form + submission data | Tables | `commander-table-operations` → CRUD on fb_forms, fb_submissions |
| Webhook delivery on submit | Connections | `connection-webhook-receiver` → POST to configured URLs |
| Post-submission automations | Automations | `commander-automation-operations` → conditional triggers |
| Contact creation from email | Contacts | `commander-contacts` → auto-create from form email fields |
| Notification emails | Email | `commander-email-send` → notify form owner on submission |

## Critical Rules

- All data lives in Commander Tables — the app is the view + logic layer
- Auth via Clerk: `useAuth().getToken()` → Bearer token on all API calls (admin/builder)
- Public form routes (`/f/:slug`) do NOT require auth — anyone can submit
- API calls POST to `${SUPABASE_URL}/functions/v1/{function-name}` with `{ action, data }` body
- Fields stored as jsonb array on fb_forms — NOT in a separate table
- Submission data stored as `{ field_id: value }` jsonb map on fb_submissions
- Design tokens: Indigo `#6366F1` primary, White `#FFFFFF` background, Green `#059669` submitted, Yellow `#D97706` partial, Red `#DC2626` error
- Use Geist font family
- All tables scoped by `organization_id` with RLS policies
- Public forms need a public-access edge function (no auth) for rendering and submission

## How to Build

1. Read the PRD: `docs/01-planning/product-requirements/form-builder-prd.md`
2. Work through each phase prompt in order
3. Update the YAML `status` field as you go: `todo` → `in-progress` → `review` → `done`
4. Write session briefs in `docs/02-working/sessions/completed/` between sessions

## Quick Reference

| What | How |
|------|-----|
| Dev server | `npm run dev` |
| Build | `npm run build` |
| Tables API | `commander-table-operations` → `query`, `insert`, `update`, `delete` |
| Public form URL | `/f/:slug` (no auth required) |
| Webhook delivery | `connection-webhook-receiver` → POST on submission |
| Contact creation | `commander-contacts` → create from email field |
| Email notify | `commander-email-send` → notify form owner |
