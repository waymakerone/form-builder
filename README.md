# Custom Form Builder

A complete form builder app built on WaymakerOS. Design custom forms with drag-and-drop, publish them as public URLs, collect submissions in Commander Tables, trigger webhooks, send notifications, and track analytics — all integrated with Commander Tables, Connections, Automations, Contacts, and Email.

## What You Get

- **Visual Form Builder** — Drag-and-drop field palette with 16 field types, field settings panel, live preview, and multi-step form configuration
- **Public Form Renderer** — Share forms via URL (`/f/:slug`), renders any form with validation, multi-step navigation, progress bar, and success screen
- **Submission Inbox** — Table view of all responses, individual response detail, CSV export, and submission charts
- **Webhook Automations** — Trigger webhooks on submission, send email notifications to form owners, auto-create Contacts from email fields
- **Analytics Dashboard** — Submission count, completion rate, field drop-off analysis, and response trends over time

## Commander Tools Used

| Tool | How the Form Builder Uses It |
|------|------|
| **Tables** | All form and submission data (fb_forms, fb_submissions) |
| **Connections** | Webhook delivery on form submission |
| **Automations** | Post-submission conditional triggers |
| **Contacts** | Auto-create contacts from form email fields |
| **Email** | Notification emails to form owners on new submission |

## How to Build

1. Clone this blueprint into your project
2. Open `CLAUDE.md` — it's the router file for your AI coding tool
3. Read the PRD in `docs/01-planning/product-requirements/`
4. Work through the 4 phase prompts in `docs/02-working/prompts/active/`
5. Point Claude Code, Cursor, or Codex at each phase and build

**Estimated build time:** 3-4 hours across all 4 phases.

## Build Phases

| Phase | What You Get |
|-------|-------------|
| 1 — Builder & Schema | App scaffold, schema, visual form builder with field palette, drag-and-drop, field settings, live preview, multi-step config |
| 2 — Public Renderer | Public form page (`/f/:slug`), form rendering, client-side validation, multi-step navigation, file upload, submission saving |
| 3 — Webhooks & Automations | Webhook config per form, email notifications, contact auto-creation, automation rules |
| 4 — Analytics & Polish | Submission inbox, CSV export, analytics dashboard, share/embed options, mobile responsive, waymaker.config.ts |

## Prerequisites

- WaymakerOS organization with Commander access
- Commander Tables enabled
- Commander Connections for webhook delivery
- (Optional) Commander Automations for conditional post-submission triggers
- (Optional) Commander Contacts for auto-creating contacts from submissions
- (Optional) Commander Email for submission notifications
