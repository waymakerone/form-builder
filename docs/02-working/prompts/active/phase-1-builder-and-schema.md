---
sync:
  type: doc
  layer: Custom Form Builder
build:
  status: todo
  phase: 1
  priority: P0
  depends_on: []
  started_at: null
  completed_at: null
---

# Phase 1: Form Builder UI & Schema

**Goal:** App scaffold with auth, data schema (fb_forms, fb_submissions), visual form builder with field palette, drag-and-drop ordering, field settings panel, multi-step configuration, live preview, form CRUD, and form list.

**PRD Reference:** `docs/01-planning/product-requirements/form-builder-prd.md` — Phase 1

---

## What to Build

### 1. Project Setup

Create a React + Vite + TypeScript + Tailwind app.

**Files:**
- `src/main.tsx` — Clerk provider wrapper
- `src/App.tsx` — Router with routes: `/`, `/forms/:id/edit`, `/forms/:id/submissions`, `/forms/:id/automations`, `/f/:slug`, `/dashboard`
- `src/lib/api.ts` — Authenticated fetch helper for Commander Tables
- `src/lib/storage.ts` — Supabase Storage helper for file uploads
- `src/lib/types.ts` — TypeScript interfaces for Form, FormField, Submission
- `src/lib/slug.ts` — Slug generation utility (title → slug, uniqueness check)
- `src/index.css` — Tailwind base + design tokens

**Auth pattern:**
```typescript
import { useAuth } from '@clerk/clerk-react'

const { getToken } = useAuth()
const token = await getToken()

const res = await fetch(`${SUPABASE_URL}/functions/v1/commander-table-operations`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`,
  },
  body: JSON.stringify({ action: 'query', data: { table: 'fb_forms', filters: {} } }),
})
```

### 2. Database Schema

Create these tables in Commander Tables. Use the API or run migrations directly.

**fb_forms:**

```sql
CREATE TABLE fb_forms (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id text NOT NULL,
  title text NOT NULL,
  slug text NOT NULL,
  description text,
  status text NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'active', 'closed')),
  fields jsonb NOT NULL DEFAULT '[]'::jsonb,
  settings jsonb NOT NULL DEFAULT '{}'::jsonb,
  theme jsonb NOT NULL DEFAULT '{}'::jsonb,
  submission_count integer NOT NULL DEFAULT 0,
  created_by text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (organization_id, slug)
);
```

**fb_submissions:**

```sql
CREATE TABLE fb_submissions (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id text NOT NULL,
  form_id uuid NOT NULL REFERENCES fb_forms(id) ON DELETE CASCADE,
  data jsonb NOT NULL DEFAULT '{}'::jsonb,
  metadata jsonb DEFAULT '{}'::jsonb,
  submitted_by text,
  status text NOT NULL DEFAULT 'complete' CHECK (status IN ('complete', 'partial')),
  created_at timestamptz NOT NULL DEFAULT now()
);
```

### 3. TypeScript Interfaces

**File:** `src/lib/types.ts`

```typescript
type FieldType =
  | 'short_text' | 'long_text' | 'email' | 'number' | 'phone' | 'url' | 'date'
  | 'select' | 'multi_select' | 'checkbox' | 'radio'
  | 'file_upload' | 'rating' | 'scale'
  | 'section_break' | 'heading';

interface FieldValidation {
  min_length?: number;
  max_length?: number;
  min?: number;
  max?: number;
  pattern?: string;
  allowed_file_types?: string[];
  max_file_size?: number;
}

interface FieldConditional {
  show_when: {
    field_id: string;
    operator: 'equals' | 'not_equals' | 'contains' | 'not_empty';
    value: string;
  };
}

interface FormField {
  id: string;
  type: FieldType;
  label: string;
  placeholder?: string;
  description?: string;
  required: boolean;
  validation?: FieldValidation;
  options?: string[];
  conditional?: FieldConditional | null;
  step: number;
  sort_order: number;
}

interface FormSettings {
  is_multi_step: boolean;
  steps: { title: string; description?: string }[];
  submit_button_text: string;
  success_message: string;
  redirect_url?: string;
  notifications_email?: string;
  requires_login: boolean;
  max_submissions?: number | null;
  close_date?: string | null;
}

interface FormTheme {
  primary_color: string;
  background_color: string;
  font_family: string;
  logo_url?: string | null;
}

interface Form {
  id: string;
  organization_id: string;
  title: string;
  slug: string;
  description?: string;
  status: 'draft' | 'active' | 'closed';
  fields: FormField[];
  settings: FormSettings;
  theme: FormTheme;
  submission_count: number;
  created_by: string;
  created_at: string;
  updated_at: string;
}

interface Submission {
  id: string;
  organization_id: string;
  form_id: string;
  data: Record<string, unknown>;
  metadata: {
    ip?: string;
    user_agent?: string;
    referrer?: string;
    submitted_at_local?: string;
  };
  submitted_by?: string;
  status: 'complete' | 'partial';
  created_at: string;
}
```

### 4. API Layer

Create a service module for each entity:

```
src/services/
├── forms.ts          — list, get, create, update, delete, publish, close
├── submissions.ts    — list, get, create (public), delete
└── storage.ts        — uploadFile, getFileUrl, deleteFile
```

All table operations go through `commander-table-operations` edge function with the appropriate table name and action.

**Forms service example:**
```typescript
// src/services/forms.ts
export async function listForms(token: string): Promise<Form[]> {
  const res = await fetch(`${SUPABASE_URL}/functions/v1/commander-table-operations`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${token}`,
    },
    body: JSON.stringify({
      action: 'query',
      data: { table: 'fb_forms', order_by: 'updated_at', order_dir: 'desc' },
    }),
  });
  return res.json();
}

export async function createForm(token: string, form: Partial<Form>): Promise<Form> {
  const res = await fetch(`${SUPABASE_URL}/functions/v1/commander-table-operations`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${token}`,
    },
    body: JSON.stringify({
      action: 'insert',
      data: { table: 'fb_forms', record: form },
    }),
  });
  return res.json();
}
```

### 5. Form List (/)

The home page. A grid of form cards with summary stats and quick actions.

**Summary bar at top:**
- Total forms (count)
- Active forms (count)
- Total submissions (sum of all submission_count)

**Form cards (grid layout, 3 columns on desktop, 1 on mobile):**
- Form title (truncated if long)
- Description (1 line, truncated)
- Status badge: draft (grey), active (green), closed (red)
- Submission count with icon
- Created date (relative: "2 days ago")
- Quick actions menu: Edit, Duplicate, Share Link (if active), Archive

**Actions:**
- "New Form" button → opens create form modal (title, description, optional template)
- Click card → navigate to form builder (`/forms/:id/edit`)

**Empty state:** "No forms yet. Create your first form to start collecting responses." with New Form button.

### 6. Form Builder (/forms/:id/edit)

The visual form builder — the core of the app. Three-panel layout.

**Top bar:**
- Back button (← to form list)
- Form title (inline editable)
- Status indicator (draft/active/closed)
- Save button (saves form to Commander Tables)
- Preview button (toggles live preview)
- Publish button (sets status to active, generates public URL)

**Panel 1 — Field Palette (left sidebar, 240px):**
A list of all 16 field types, grouped by category. Each is a draggable item.

```
Text Inputs
  ├── Short Text
  ├── Long Text
  ├── Email
  ├── Number
  ├── Phone
  └── URL

Choices
  ├── Select (Dropdown)
  ├── Multi-Select
  ├── Checkbox
  └── Radio

Date & Rating
  ├── Date
  ├── Rating (Stars)
  └── Scale (1-10)

Media
  └── File Upload

Layout
  ├── Section Break
  └── Heading
```

Each palette item: icon + label. Drag from palette to canvas to add a field.

**Panel 2 — Canvas (center, flexible width):**
The form layout. Shows all fields in order. Each field rendered as a card:
- Drag handle (left edge) — reorder by dragging
- Field type icon + label
- Preview of the field (actual input rendered in view-only mode)
- Required indicator (red asterisk if required)
- Step badge (if multi-step: "Step 1", "Step 2")
- Click to select → opens settings in Panel 3
- Delete button (X icon, top right)

**Drag-and-drop implementation using @dnd-kit:**
```typescript
import { DndContext, closestCenter } from '@dnd-kit/core';
import { SortableContext, verticalListSortingStrategy, useSortable } from '@dnd-kit/sortable';
import { CSS } from '@dnd-kit/utilities';

// Each field in the canvas is a SortableItem
function SortableField({ field, onSelect, onDelete }: SortableFieldProps) {
  const { attributes, listeners, setNodeRef, transform, transition } = useSortable({ id: field.id });
  const style = { transform: CSS.Transform.toString(transform), transition };

  return (
    <div ref={setNodeRef} style={style} {...attributes}>
      <div {...listeners} className="drag-handle">⠿</div>
      <FieldPreview field={field} />
      <button onClick={() => onSelect(field)}>Settings</button>
      <button onClick={() => onDelete(field.id)}>×</button>
    </div>
  );
}
```

**Dropping from palette to canvas:**
- Drag a field type from the palette
- Drop onto the canvas at the desired position
- Creates a new FormField with default values:
  - `id`: generated nanoid
  - `type`: the dragged type
  - `label`: default label ("Short Text", "Email", etc.)
  - `required`: false
  - `step`: current active step (0 for single-step)
  - `sort_order`: position in the list

**Panel 3 — Field Settings (right sidebar, 320px):**
When a field is selected on the canvas, show its settings:

**Common settings (all field types):**
- Label (text input)
- Placeholder (text input)
- Description / Help Text (text input)
- Required (toggle)
- Conditional Logic:
  - "Show this field when..." toggle
  - Field dropdown (select another field)
  - Operator: equals, not equals, contains, not empty
  - Value (text input or option selector)

**Type-specific settings:**

| Field Type | Extra Settings |
|-----------|---------------|
| short_text | Min length, Max length, Pattern (regex) |
| long_text | Min length, Max length, Rows |
| email | (none — validation built in) |
| number | Min, Max, Step |
| phone | Pattern |
| url | (none — validation built in) |
| date | (none) |
| select | Options list (add/remove/reorder options) |
| multi_select | Options list, Min selections, Max selections |
| checkbox | Options list, Min checked, Max checked |
| radio | Options list |
| file_upload | Allowed file types (checkboxes), Max file size |
| rating | (none — always 1-5 stars) |
| scale | Min (default 1), Max (default 10), Labels for min/max |
| section_break | (none — purely visual) |
| heading | (none — label is the heading text) |

**Options editor (for select, multi_select, checkbox, radio):**
- List of option values
- Each option: text input + drag handle + delete button
- "Add Option" button at bottom
- Drag to reorder options

### 7. Multi-Step Configuration

For forms with multiple steps/pages.

**Step management (bottom bar of builder):**
- Visual step bar showing all steps: "Step 1 | Step 2 | Step 3 | +"
- Click "+" to add a new step
- Click a step to activate it (canvas filters to fields in that step)
- Drag fields between steps by changing step assignment in settings
- Step settings modal: step title, step description
- Delete step (moves fields to previous step)

**Form settings for multi-step:**
```typescript
settings: {
  is_multi_step: true,
  steps: [
    { title: "Your Details", description: "Tell us about yourself" },
    { title: "Your Feedback", description: "Share your thoughts" },
    { title: "Wrap Up", description: "Almost done!" }
  ],
  // ...
}
```

### 8. Form Settings Panel

Accessible from a "Settings" tab/button in the builder.

**General settings:**
- Form title (text)
- Form description (textarea)
- Slug (auto-generated from title, editable, shows preview URL)
- Status (draft / active / closed)

**Submission settings:**
- Submit button text (default: "Submit")
- Success message (rich text or plain text)
- Redirect URL (optional — redirect after submission instead of showing success message)
- Notifications email (email address to notify on submission)
- Requires login (toggle — require Clerk auth to submit)
- Max submissions (number, optional — close form after N submissions)
- Close date (date picker, optional — auto-close form after this date)

**Theme settings:**
- Primary color (color picker, default: `#6366F1`)
- Background color (color picker, default: `#FFFFFF`)
- Font family (dropdown: Geist, Inter, System)
- Logo upload (image upload, optional — shown at top of public form)

### 9. Live Preview

A preview mode within the builder that shows the form as a respondent would see it.

**Toggle:** "Preview" button in the top bar switches the center panel from builder canvas to preview renderer.

**Preview renders:**
- Form title and description
- All fields in order, rendered as actual inputs (not builder cards)
- Multi-step navigation (if multi-step)
- Submit button
- Theme applied (colors, font, logo)
- Validation indicators (required fields marked)

**Preview is read-only:** Inputs are visible but submissions are not saved.

### 10. Design Tokens

Use a creative, builder-focused design:
- Font: `Geist` (load from Google Fonts or CDN)
- Primary: `#6366F1` (indigo) — primary buttons, links, active states, selected field highlight
- Background: `#FFFFFF` (white) — page background
- Surface: `#F9FAFB` (off-white) — card backgrounds, palette, settings panel
- Text: `#111827` (near-black)
- Text Muted: `#6B7280` (grey)
- Green: `#059669` — active status, submitted indicator
- Yellow: `#D97706` — partial submissions, warning states
- Red: `#DC2626` — error states, closed status, required indicators
- Border: `#E5E7EB`
- Selected: `#EEF2FF` (indigo-50) — selected field background in builder
- Cards: white, `border-radius: 12px`, subtle shadow
- Spacing: 8px base grid
- Palette items: `border-radius: 8px`, hover highlight, grab cursor

---

## Acceptance Criteria

- [ ] App loads with Clerk auth (sign-in required for admin/builder)
- [ ] Form list shows all forms as cards with title, status, submission count
- [ ] "New Form" creates a form with title and navigates to builder
- [ ] Form builder loads with three-panel layout (palette, canvas, settings)
- [ ] All 16 field types appear in the palette, grouped by category
- [ ] Dragging a field from palette to canvas adds it to the form
- [ ] Fields on canvas can be reordered via drag-and-drop
- [ ] Clicking a field on canvas opens its settings in the right panel
- [ ] Field settings save correctly: label, placeholder, required, validation, options
- [ ] Options editor works for select/multi_select/checkbox/radio (add, remove, reorder)
- [ ] Conditional logic configuration works (show field when other field equals value)
- [ ] Multi-step form configuration works (add steps, assign fields to steps)
- [ ] Form settings save correctly (title, description, slug, submit text, success message)
- [ ] Theme settings apply (primary color, background, font)
- [ ] Live preview toggle shows the form as a respondent would see it
- [ ] Form publish changes status to active and shows public URL
- [ ] Slug auto-generates from title and is unique per organization
- [ ] Delete field from canvas works with confirmation
- [ ] Save form persists all fields, settings, and theme to Commander Tables
- [ ] Empty canvas state: "Drag fields from the palette to start building your form"
- [ ] Responsive: builder usable on tablet+ (1024px minimum width)
