# Custom Form Builder — Product Requirements

**Status:** Approved
**Author:** Waymaker
**Date:** 2026-03-04
**Last Updated:** 2026-03-04

## Problem Statement

Every organisation collects information from external people — customer feedback, event registrations, job applications, contact requests, order forms, surveys. The workflow is universal: design a form, publish it, collect responses, and do something with the data. Yet most SMBs are stuck between two bad options: pay $25-80/month for Typeform, Tally, or JotForm and fight with limited integrations and data export formats that don't connect to their internal systems — or build ugly Google Forms that look unprofessional and dump data into disconnected spreadsheets.

The core workflow is simple: design a form with the right fields, publish it with a shareable URL, collect submissions, and trigger actions (webhook, email notification, contact creation). Modern form builders have added drag-and-drop, conditional logic, multi-step flows, and analytics — but the data still lives in a silo, disconnected from the rest of the business.

This blueprint builds a custom form builder as a WaymakerOS app. Forms and submissions live in Commander Tables (the same database that holds tasks, contacts, and deals). Webhooks fire through Commander Connections. Automations trigger through Commander Automations. Contacts auto-create through Commander Contacts. The app is the builder and renderer — Commander is the data layer. The result is a form builder that's part of the operating system, not a standalone tool with its own silo.

## Goals

1. **Visual form builder** — Drag-and-drop field palette with 16 field types, field settings, multi-step configuration, theming, and live preview
2. **Public form renderer** — Publish forms at `/f/:slug`, renders any form with validation, multi-step navigation, progress bar, and success screen
3. **Submission management** — Inbox of all responses with table view, individual detail, CSV export, and charts
4. **Post-submission automations** — Webhook delivery, email notifications, contact creation from form data
5. **Form analytics** — Submission count, completion rate, field drop-off, response trends

## Non-Goals

- This is NOT a full survey platform — no advanced branching logic trees, piping, or randomisation
- This is NOT a payment collection tool — no Stripe integration or payment fields
- This is NOT an email marketing platform — no drip campaigns or list management
- This is NOT a landing page builder — the form is the entire page, not embedded in a marketing page
- This is NOT a quiz builder — no scoring, correct answers, or grade calculations

## Data Model

### Core Objects

**Form** — A form definition with its fields, settings, and theme.
- Core fields: title, slug (unique per org for public URL), description, status (draft, active, closed)
- Fields: jsonb array of field definitions (ordered, each with type, label, validation, options, conditional logic, step assignment)
- Settings: is_multi_step, steps, submit_button_text, success_message, redirect_url, notifications_email, requires_login, max_submissions, close_date
- Theme: primary_color, background_color, font_family, logo_url
- Tracking: submission_count, created_by, created_at, updated_at

**Field** (denormalised in fields jsonb, typed here for reference) — A single field within a form.
- Core: id (unique within form), type, label, placeholder, description (help text), required, sort_order
- Validation: min_length, max_length, min, max, pattern, allowed_file_types, max_file_size
- Options: text array for select, multi_select, radio, checkbox types
- Logic: conditional show/hide based on another field's value
- Multi-step: step assignment (which step this field belongs to)

**Submission** — One respondent's answers to a form.
- Core: form_id (FK), data (jsonb `{ field_id: value }` map), status (complete, partial)
- Metadata: ip, user_agent, referrer, submitted_at_local
- Ownership: submitted_by (Clerk user ID if logged in, null for anonymous)
- Tracking: organization_id, created_at

### Tables Schema (Commander Tables)

```
fb_forms
├── id (uuid, PK)
├── organization_id (text, FK → Clerk org)
├── title (text, required)
├── slug (text, unique per org — for public URL)
├── description (text, nullable)
├── status (text: draft, active, closed)
├── fields (jsonb, required — ordered array of field definitions)
├── settings (jsonb — { is_multi_step, steps, submit_button_text, success_message, redirect_url, notifications_email, requires_login, max_submissions, close_date })
├── theme (jsonb — { primary_color, background_color, font_family, logo_url })
├── submission_count (integer, default 0)
├── created_by (text, Clerk user ID)
├── created_at (timestamptz)
└── updated_at (timestamptz)

fb_submissions
├── id (uuid, PK)
├── organization_id (text)
├── form_id (uuid, FK → fb_forms)
├── data (jsonb, required — { field_id: value } map)
├── metadata (jsonb — { ip, user_agent, referrer, submitted_at_local })
├── submitted_by (text, nullable — Clerk user ID if logged in)
├── status (text: complete, partial)
└── created_at (timestamptz)
```

### Field Type Reference

| Type | Renders As | Options | Validation |
|------|-----------|---------|------------|
| short_text | Single-line text input | — | min_length, max_length, pattern |
| long_text | Multi-line textarea | — | min_length, max_length |
| email | Email input | — | Email format |
| number | Number input | — | min, max |
| phone | Phone input | — | Phone format pattern |
| url | URL input | — | URL format |
| date | Date picker | — | — |
| select | Dropdown | options[] | Required selection |
| multi_select | Multi-select dropdown | options[] | Min/max selections |
| checkbox | Checkbox group | options[] | Min/max checked |
| radio | Radio button group | options[] | Required selection |
| file_upload | File upload zone | — | allowed_file_types, max_file_size |
| rating | Star rating (1-5) | — | — |
| scale | Numeric scale (1-10) | — | min, max |
| section_break | Visual divider | — | — |
| heading | Section heading text | — | — |

### Field Object Schema

```typescript
interface FormField {
  id: string;               // unique within form (uuid or nanoid)
  type: FieldType;
  label: string;            // required
  placeholder?: string;
  description?: string;     // help text below the field
  required: boolean;        // default false
  validation?: {
    min_length?: number;
    max_length?: number;
    min?: number;
    max?: number;
    pattern?: string;       // regex pattern
    allowed_file_types?: string[];  // e.g., ['image/jpeg', 'application/pdf']
    max_file_size?: number;         // bytes
  };
  options?: string[];       // for select, multi_select, radio, checkbox
  conditional?: {
    show_when: {
      field_id: string;     // field to watch
      operator: 'equals' | 'not_equals' | 'contains' | 'not_empty';
      value: string;
    };
  } | null;
  step: number;             // which step (0-indexed), 0 for single-step forms
  sort_order: number;       // ordering within the step
}
```

### Commander Integration Map

| Action | Commander Tool | How |
|--------|---------------|-----|
| All form + submission data | Tables | `commander-table-operations` → CRUD on fb_forms, fb_submissions |
| Webhook delivery on submit | Connections | `connection-webhook-receiver` → POST submission data to configured webhook URLs |
| Automation triggers | Automations | `commander-automation-operations` → if field X = value, do Y |
| Contact auto-creation | Contacts | `commander-contacts` → create contact from form email + name fields |
| Owner email notification | Email | `commander-email-send` → notify form owner on new submission |

## Proposed Solution

### Overview

A dual-mode app deployed to Waymaker Host: an internal (EX) admin interface for building and managing forms, and a public (CX) renderer for respondents to fill out forms. All data lives in Commander Tables. Webhooks fire through Commander Connections. Automations trigger through Commander Automations.

The admin app is the builder, inbox, and analytics layer. The public renderer is the form experience. Commander is the data layer and the automation engine.

### Key Views

1. **Form List** (`/`) — Home page. Grid/list of all forms, filterable by status (draft, active, closed). Each card shows title, status badge, submission count, created date. Quick actions: edit, duplicate, archive, share link.

2. **Form Builder** (`/forms/:id/edit`) — The visual builder. Three-panel layout: (a) Field Palette sidebar — all 16 field types as draggable items. (b) Canvas — the form layout where fields are arranged via drag-and-drop. (c) Field Settings panel — click any field on the canvas to edit its properties (label, placeholder, required, validation, options, conditional logic). Top bar: form title, status toggle, save, preview, publish. Bottom bar: multi-step configuration (add/remove steps, assign fields to steps).

3. **Live Preview** (within builder) — Toggle to see the form as a respondent would. Renders the form with the current theme, validates field configuration, shows multi-step navigation. Side-by-side or overlay mode.

4. **Public Form** (`/f/:slug`) — The respondent-facing form. No auth required (unless form settings require login). Renders all fields by type, handles validation, multi-step navigation with progress bar, file upload, and success screen. Branded with form theme.

5. **Submissions** (`/forms/:id/submissions`) — Inbox of all responses. Table view: one row per submission, columns auto-generated from form fields. Click to view individual response detail. CSV export. Submission trend chart.

6. **Automations** (`/forms/:id/automations`) — Configure post-submission actions: webhook URLs, email notification recipients, contact creation mapping, automation rules.

7. **Dashboard** (`/dashboard`) — Aggregate analytics across all forms: total submissions, active forms, completion rates, response trends over time, top forms by submission count.

### User Flow

1. Admin opens Form Builder from Host
2. Clicks "New Form" → enters title and description
3. Drags fields from the palette onto the canvas: name (short_text), email (email), message (long_text), rating (rating)
4. Clicks each field to configure: set email as required, add placeholder text, set rating label to "How would you rate us?"
5. Toggles live preview to check the layout
6. Configures form settings: success message "Thank you for your feedback!", notification email
7. Publishes the form → status changes to active
8. Copies the public URL: `/f/customer-feedback`
9. Shares the link via email, website embed, or QR code
10. Respondent opens the link, fills in the form, submits
11. Submission appears in the inbox, webhook fires, email notification sent to admin
12. Admin reviews submissions, exports CSV for analysis

## Scope

### Phase 1 (MVP) — Form Builder UI & Schema

- [ ] App scaffold: React + Vite + Tailwind + Clerk auth
- [ ] Tables schema: fb_forms, fb_submissions
- [ ] API layer: CRUD operations for forms and submissions via authenticated edge function
- [ ] Form list page with status badges and submission counts
- [ ] Form builder page with three-panel layout
- [ ] Field palette sidebar with all 16 field types as draggable items
- [ ] Canvas with drag-and-drop field ordering (@dnd-kit)
- [ ] Field settings panel (click field → edit label, placeholder, required, validation, options)
- [ ] Multi-step form configuration (add step breaks, assign fields to steps)
- [ ] Form settings (title, description, submit button text, success message, redirect URL)
- [ ] Form theming (primary color, background color, font family, logo upload)
- [ ] Live preview toggle (see form as respondent would)
- [ ] Form status management (draft → active → closed)
- [ ] Slug generation from title (auto-generate, editable)

### Phase 2 — Public Form Renderer

- [ ] Public form route (`/f/:slug` — no auth required)
- [ ] Form renderer that reads the fields jsonb and renders each field type
- [ ] Client-side validation (required, email format, min/max length, number ranges)
- [ ] Multi-step navigation (next/prev buttons, progress bar, step indicator)
- [ ] File upload to Supabase Storage for file_upload fields
- [ ] Submission saving to fb_submissions
- [ ] Success screen (custom message or redirect URL)
- [ ] Partial save (save progress for multi-step forms)
- [ ] Conditional field visibility (show/hide based on other field values)
- [ ] Form theming applied (primary color, background, font, logo)
- [ ] Form closed state (show "This form is no longer accepting responses")
- [ ] Max submissions enforcement (disable form when limit reached)

### Phase 3 — Webhooks & Automations

- [ ] Webhook configuration per form (URL, custom headers, events)
- [ ] Webhook delivery on submission (connection-webhook-receiver pattern)
- [ ] Email notification to form owner on new submission (commander-email-send)
- [ ] Auto-create Contact from submission email field (commander-contacts)
- [ ] Automation rules per form (if field X = value, do Y) via commander-automation-operations
- [ ] Submission confirmation email to respondent (optional, configurable)
- [ ] Webhook delivery log (success/failure status per delivery)
- [ ] Retry failed webhooks

### Phase 4 — Analytics Dashboard & Polish

- [ ] Submission inbox (`/forms/:id/submissions`) — table view of all responses
- [ ] Individual response detail view
- [ ] CSV export of all submissions for a form
- [ ] Form analytics: submissions over time (bar chart), completion rate, average time to complete
- [ ] Field-level analytics: which fields get skipped or cause drop-off
- [ ] Share options: copy URL, embed code (iframe), QR code generation
- [ ] Duplicate form (clone with new slug)
- [ ] Mobile responsive (form renders well on mobile, builder usable on tablet+)
- [ ] waymaker.config.ts manifest for Host Schema
- [ ] Deploy-ready configuration
- [ ] Loading skeletons on all views
- [ ] Toast notifications on all actions

### Out of Scope

- Advanced branching logic trees (multi-path conditional flows)
- Payment collection fields (Stripe/PayPal integration)
- Email marketing integration (drip campaigns, list management)
- Quiz scoring and grading
- File upload to external storage (S3, Google Drive)
- Form versioning (A/B testing with statistical significance)
- Collaborative form editing (real-time multi-user)
- Custom CSS injection on public forms
- CAPTCHA or bot protection (future platform feature)

## Success Criteria

| Metric | Target |
|--------|--------|
| Form creation (simple form) | < 3 minutes to create a 5-field form |
| Form publishing | < 10 seconds from builder to live public URL |
| Submission time (respondent) | < 60 seconds for a 5-field form |
| Submission inbox | All responses visible with field columns in < 2 seconds |
| Webhook delivery | < 5 seconds from submission to webhook POST |
| Build time (with AI) | < 4 hours for all 4 phases |

## Dependencies

- WaymakerOS organization with Commander access
- Commander Tables for data storage
- Supabase Storage for file upload fields
- (Optional) Commander Connections for webhook delivery
- (Optional) Commander Automations for conditional triggers
- (Optional) Commander Contacts for auto-creating contacts
- (Optional) Commander Email for submission notifications

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Complex drag-and-drop UX | Medium | Medium | Use proven @dnd-kit library; start with simple ordering before nested steps |
| Public form security | Medium | High | Rate limiting on submissions, input sanitisation, file type validation |
| Large forms with many fields | Low | Medium | Virtualise field list if > 50 fields; jsonb handles large arrays well |
| Webhook delivery failures | Medium | Low | Retry mechanism with exponential backoff; delivery log for debugging |
| File upload abuse | Medium | Medium | Max file size limits, allowed type restrictions, storage quotas per org |

## Open Questions

- [x] Internal (EX) or external (CX)? **Both — EX for builder/admin, CX for public form renderer**
- [x] Field types to support? **16 types — see Field Type Reference**
- [x] Multi-step forms? **Yes — configurable step breaks with progress bar**
- [x] Conditional logic? **Simple show/hide based on one field's value**
- [ ] CAPTCHA for public forms? **Out of scope — future platform feature**
- [ ] Custom CSS on public forms? **Out of scope — theming covers primary use cases**
