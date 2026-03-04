---
sync:
  type: doc
  layer: Custom Form Builder
build:
  status: todo
  phase: 4
  priority: P0
  depends_on: ["phase-3-webhooks-and-automations"]
  started_at: null
  completed_at: null
---

# Phase 4: Analytics Dashboard & Polish

**Goal:** Submission inbox with table view and individual response detail, CSV export, form analytics (submission trends, completion rate, field drop-off), share/embed options, duplicate form, mobile responsive layouts, and final polish.

**PRD Reference:** `docs/01-planning/product-requirements/form-builder-prd.md` — Phase 4

---

## What to Build

### 1. Submission Inbox

A table view of all submissions for a form.

**Route:** `/forms/:id/submissions`

**Table columns (auto-generated from form fields):**
- Submission # (auto-increment, newest first)
- Status badge: complete (green), partial (yellow)
- Submitted at (relative: "2 hours ago")
- Submitted by (name if logged in, "Anonymous" if not)
- Columns for each form field (truncated values):
  - Short text / long text → first 50 chars
  - Email → full email
  - Number → formatted number
  - Select / radio → selected option
  - Multi-select / checkbox → comma-joined options
  - Rating → star display (e.g., "4/5")
  - Scale → number
  - File upload → "File attached" link
  - Date → formatted date
  - Section break / heading → (hidden columns)

**Interactions:**
- Click row → individual response detail
- Checkbox select → bulk actions (delete)
- Sort by any column
- Search across all text fields
- Filter by status (complete, partial)
- Filter by date range

**Header stats:**
- Total submissions count
- Complete vs partial count
- Last submission timestamp

**Empty state:** "No submissions yet. Share your form to start collecting responses." with Share button.

### 2. Individual Response Detail

Full view of a single submission.

**Route:** `/forms/:id/submissions/:submissionId`

**Layout:**
- Back button (← to submissions list)
- Header: "Response #[number]" with status badge and timestamp
- Submitted by (name or "Anonymous")
- Metadata: user agent, referrer, local time

**Response display:**
Each field rendered as a read-only pair:
- Field label (grey, small)
- Submitted value (black, normal size)
- For file uploads: file preview or download link
- For ratings: star display
- For scales: number with min-max context
- For empty fields: "—" (dash)

**Actions:**
- Delete submission (confirm dialog)
- Export this response as CSV (single row)
- Back to list

### 3. CSV Export

Export all submissions for a form as a CSV file.

**Export button:** "Export CSV" button on the submissions inbox header.

**CSV format:**
```
Submission #,Status,Submitted At,Submitted By,[Field 1 Label],[Field 2 Label],...
1,complete,2026-03-04T10:30:00Z,Anonymous,John Doe,john@example.com,...
2,complete,2026-03-04T11:15:00Z,user_abc,Jane Smith,jane@example.com,...
```

**Implementation:**
```typescript
function exportSubmissionsCSV(form: Form, submissions: Submission[]) {
  // Build header row from form fields
  const inputFields = form.fields.filter(f => f.type !== 'section_break' && f.type !== 'heading');
  const headers = ['Submission #', 'Status', 'Submitted At', 'Submitted By', ...inputFields.map(f => f.label)];

  // Build data rows
  const rows = submissions.map((sub, index) => [
    submissions.length - index,  // Submission number (newest = highest)
    sub.status,
    sub.created_at,
    sub.submitted_by || 'Anonymous',
    ...inputFields.map(f => formatCSVValue(sub.data[f.id], f.type)),
  ]);

  // Generate CSV
  const csv = [headers, ...rows]
    .map(row => row.map(cell => `"${String(cell || '').replace(/"/g, '""')}"`).join(','))
    .join('\n');

  // Download
  const blob = new Blob([csv], { type: 'text/csv' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `${form.slug}-submissions-${new Date().toISOString().split('T')[0]}.csv`;
  a.click();
  URL.revokeObjectURL(url);
}
```

**Show toast:** "Exported [N] submissions to CSV"

### 4. Form Analytics

Analytics dashboard for each form.

**Route:** Accessible from `/forms/:id/submissions` as a tab or toggle (Table View | Analytics View).

**Charts and metrics:**

**Submissions Over Time (bar chart):**
- X-axis: dates (last 30 days, or all time if < 30 days of data)
- Y-axis: submission count
- One bar per day
- Use `recharts` BarChart
- Hover: show exact count and date

**Completion Rate (metric card):**
- Percentage: `(complete submissions / total submissions) * 100`
- Visual: large percentage number with a progress ring
- Below: "X of Y submissions completed"

**Average Completion Time (metric card):**
- Calculate from submission timestamps (time between page load and submission)
- Display: "Average: 2m 34s"
- Note: requires tracking page load time in submission metadata

**Response Trend (line chart):**
- Cumulative submissions over time
- Shows growth pattern

**Field Drop-Off Analysis (for multi-step forms):**
- Horizontal funnel chart or bar chart
- Each step: how many respondents reached that step
- Shows where people abandon the form
- Calculate from partial submissions (which step they reached based on filled fields)

```typescript
interface FormAnalytics {
  totalSubmissions: number;
  completeSubmissions: number;
  partialSubmissions: number;
  completionRate: number;
  averageCompletionTime: number | null;  // seconds
  submissionsOverTime: { date: string; count: number }[];
  stepDropOff: { step: number; stepTitle: string; reached: number; completed: number }[];
  fieldSkipRate: { fieldId: string; fieldLabel: string; skipRate: number }[];
}

function calculateFormAnalytics(form: Form, submissions: Submission[]): FormAnalytics {
  // ... calculate all analytics from raw submission data
}
```

### 5. Field-Level Analytics

Which fields get skipped or have the highest error rates.

**Field skip rate table:**
- Field label
- Response count (how many people filled this field)
- Skip rate (percentage who left it empty — even non-required fields)
- Average value (for number, rating, scale fields)
- Most common value (for select, radio fields — top 3)

**Implementation:**
```typescript
function calculateFieldAnalytics(form: Form, submissions: Submission[]): FieldAnalytics[] {
  return form.fields
    .filter(f => f.type !== 'section_break' && f.type !== 'heading')
    .map(field => {
      const values = submissions.map(s => s.data[field.id]).filter(v => v !== undefined && v !== null && v !== '');
      const skipCount = submissions.length - values.length;

      return {
        fieldId: field.id,
        fieldLabel: field.label,
        responseCount: values.length,
        skipRate: submissions.length > 0 ? (skipCount / submissions.length) * 100 : 0,
        averageValue: getAverageIfNumeric(field, values),
        topValues: getTopValues(values, 3),
      };
    });
}
```

### 6. Share & Embed Options

Multiple ways to distribute a form.

**Share modal (accessible from form builder and form list):**

**Tab 1: Link**
- Public URL: `https://yourapp.waymakerone.com/f/your-form-slug`
- Copy button (with "Copied!" toast)
- QR code generation (use a lightweight QR library like `qrcode`)
- QR code download button (PNG)

**Tab 2: Embed**
- Iframe embed code:
  ```html
  <iframe src="https://yourapp.waymakerone.com/f/your-form-slug" width="100%" height="600" frameborder="0"></iframe>
  ```
- Copy embed code button
- Adjustable height (300, 400, 500, 600, 800, or custom)

**Tab 3: QR Code**
- Large QR code preview
- Download as PNG
- Download as SVG
- Customise: foreground color (default: black), background color (default: white)

### 7. Duplicate Form

Clone an existing form with a new slug.

**Duplicate flow:**
1. Click "Duplicate" in form list or form builder menu
2. Creates a new form with:
   - Title: "[Original Title] (Copy)"
   - Slug: `[original-slug]-copy` (or `-copy-2` if exists)
   - Status: draft (always starts as draft)
   - Same fields, settings, and theme
   - Submission count: 0
   - New created_at/updated_at
3. Navigate to the new form's builder

**Implementation:**
```typescript
async function duplicateForm(token: string, formId: string): Promise<Form> {
  const original = await getForm(token, formId);
  const newForm = {
    ...original,
    id: undefined,  // Let the DB generate a new ID
    title: `${original.title} (Copy)`,
    slug: await generateUniqueSlug(token, `${original.slug}-copy`),
    status: 'draft',
    submission_count: 0,
    created_at: undefined,
    updated_at: undefined,
  };
  return createForm(token, newForm);
}
```

### 8. Dashboard (/dashboard)

Aggregate analytics across all forms.

**Layout — grid of cards:**

**Row 1: Key Metrics (4 cards)**
- Total Forms (count, with active/draft/closed breakdown)
- Total Submissions (count, this month vs last month)
- Average Completion Rate (percentage across all active forms)
- Most Active Form (name + submission count this month)

**Row 2: Charts (2 cards, equal width)**
- Submissions Over Time (bar chart, last 30 days, all forms combined)
- Submissions by Form (horizontal bar chart — top 5 forms by submission count)

**Row 3: Recent Activity**
- Latest 10 submissions across all forms
- Each row: form name, submission # (linked), submitted at (relative), status badge

**Row 4: Quick Actions**
- "New Form" button
- "View All Forms" button

### 9. Mobile-Responsive Layouts

Ensure all views work well on mobile devices.

**Public form (`/f/:slug`):**
- Already designed mobile-first (single column, centered, max-width 640px)
- Inputs full-width with adequate tap targets (min 44px height)
- File upload zone: tap to open file picker
- Rating stars: large enough to tap (min 40px)
- Scale buttons: minimum 40px, wrap to multiple rows if needed
- Submit button: full-width, sticky at bottom on long forms

**Form builder (admin):**
- Minimum 1024px width recommended (show warning on smaller screens)
- On tablet (768-1024px): collapse palette to icon-only mode, settings as overlay
- On mobile (< 768px): show "Open on desktop for the best builder experience" with link to submissions inbox (which works on mobile)

**Submissions inbox:**
- Card view on mobile (instead of table)
- Each card: submission # + timestamp (header), key field values (body), status badge
- Tap card to open response detail
- Export button in header

**Dashboard:**
- Single column layout
- Charts full-width
- Key metrics: 2x2 grid on mobile
- Recent activity: compact list

### 10. Final Polish

- [ ] Loading skeletons for all data-fetching views (form list, builder, submissions, dashboard)
- [ ] Error boundaries with friendly error messages ("Something went wrong. Please try again.")
- [ ] Toast notifications for all actions:
  - Form saved
  - Form published / unpublished
  - Form duplicated
  - Submission deleted
  - CSV exported
  - Webhook configured
  - Link copied
- [ ] Keyboard shortcuts:
  - `Cmd+S` — Save form (in builder)
  - `Cmd+P` — Toggle preview (in builder)
  - `Cmd+N` — New form (on form list)
  - `Escape` — Close modals/panels
- [ ] URL-based state: submission filters in query params for shareable/bookmarkable links
- [ ] Form slug validation: only lowercase letters, numbers, and hyphens
- [ ] Auto-save in builder: save form after 3 seconds of inactivity (debounced)
- [ ] Unsaved changes warning: confirm before navigating away from builder with unsaved changes
- [ ] waymaker.config.ts manifest for Host Schema:
  ```typescript
  export default {
    name: 'Form Builder',
    tables: ['fb_forms', 'fb_submissions'],
    connections: ['webhook'],
    automations: ['submission-notify', 'submission-contact'],
  };
  ```
- [ ] Deploy-ready configuration
- [ ] Verify all CRUD operations work end-to-end
- [ ] Test complete flow: create form → add fields → publish → submit response → view in inbox → export CSV

---

## Acceptance Criteria

- [ ] Submission inbox shows all submissions in table view with auto-generated columns
- [ ] Column values are formatted correctly for each field type
- [ ] Click submission row opens individual response detail
- [ ] Response detail shows all field labels and values in read-only format
- [ ] CSV export generates correct file with all fields as columns
- [ ] CSV opens correctly in Excel and Google Sheets
- [ ] Submissions over time bar chart renders with correct daily counts
- [ ] Completion rate metric calculates and displays correctly
- [ ] Field drop-off analysis shows step-by-step funnel for multi-step forms
- [ ] Field skip rate table shows response count and skip percentage per field
- [ ] Share modal: copy link works with toast confirmation
- [ ] Share modal: embed code generates correct iframe HTML
- [ ] Share modal: QR code generates and downloads as PNG
- [ ] Duplicate form creates a copy with new slug and draft status
- [ ] Dashboard loads with all 4 metric cards, 2 charts, and recent activity
- [ ] Mobile: public form renders well (full-width inputs, touch-friendly)
- [ ] Mobile: submissions inbox shows as cards
- [ ] Mobile: dashboard single-column layout
- [ ] Loading skeletons appear during data fetches
- [ ] Toast notifications on all major actions
- [ ] Auto-save works in builder (debounced after 3 seconds)
- [ ] Unsaved changes warning on builder navigation
- [ ] waymaker.config.ts manifest created
- [ ] Deploy succeeds to Waymaker Host
