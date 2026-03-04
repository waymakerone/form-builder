---
sync:
  type: doc
  layer: Custom Form Builder
build:
  status: todo
  phase: 2
  priority: P0
  depends_on: ["phase-1-builder-and-schema"]
  started_at: null
  completed_at: null
---

# Phase 2: Public Form Renderer

**Goal:** Build the public form page (`/f/:slug`) that renders any form for respondents, handles client-side validation, multi-step navigation with progress bar, file uploads, submission saving, conditional field visibility, theming, and success screen. No auth required for public forms.

**PRD Reference:** `docs/01-planning/product-requirements/form-builder-prd.md` — Phase 2

---

## What to Build

### 1. Public Form Route

Create a public route that loads and renders a form by its slug.

**Route:** `/f/:slug` — no Clerk auth wrapper. This is the respondent-facing page.

**Loading flow:**
1. Extract slug from URL params
2. Fetch form from Commander Tables via a public edge function (no auth required):
   ```typescript
   const res = await fetch(`${SUPABASE_URL}/functions/v1/commander-table-operations`, {
     method: 'POST',
     headers: { 'Content-Type': 'application/json' },
     body: JSON.stringify({
       action: 'query',
       data: {
         table: 'fb_forms',
         filters: { slug: slug, status: 'active' },
         limit: 1,
       },
     }),
   });
   ```
3. If form not found or not active → show "Form not found" or "This form is no longer accepting responses"
4. If form found → render the form

**Note:** Public form access needs a public (no-auth) edge function or a specific public query path. Consider a `form-public-operations` edge function that only allows reading active forms and creating submissions.

**Public edge function pattern:**
```typescript
// form-public-operations edge function
// Only allows: get active form by slug, create submission
const actions = {
  'get_form': async (data) => {
    // Query fb_forms where slug = data.slug AND status = 'active'
    // Return form without organization_id or created_by (strip internal fields)
  },
  'create_submission': async (data) => {
    // Validate form_id exists and form is active
    // Validate submission data against form fields
    // Insert into fb_submissions
    // Increment fb_forms.submission_count
    // Return success
  },
};
```

### 2. Form Renderer Component

A component that takes a Form object and renders all fields by type.

**File:** `src/components/form-renderer/FormRenderer.tsx`

```typescript
interface FormRendererProps {
  form: Form;
  onSubmit: (data: Record<string, unknown>) => Promise<void>;
  isPreview?: boolean; // true when used in builder preview, disables submission
}

function FormRenderer({ form, onSubmit, isPreview }: FormRendererProps) {
  const [formData, setFormData] = useState<Record<string, unknown>>({});
  const [currentStep, setCurrentStep] = useState(0);
  const [errors, setErrors] = useState<Record<string, string>>({});

  // Filter fields for current step
  const currentFields = form.fields
    .filter(f => f.step === currentStep)
    .filter(f => shouldShowField(f, formData)) // conditional visibility
    .sort((a, b) => a.sort_order - b.sort_order);

  return (
    <div style={{
      backgroundColor: form.theme.background_color,
      fontFamily: form.theme.font_family,
    }}>
      {form.theme.logo_url && <img src={form.theme.logo_url} alt="Logo" />}
      <h1>{form.title}</h1>
      {form.description && <p>{form.description}</p>}

      {form.settings.is_multi_step && (
        <ProgressBar current={currentStep} total={form.settings.steps.length} />
      )}

      {currentFields.map(field => (
        <FieldRenderer
          key={field.id}
          field={field}
          value={formData[field.id]}
          error={errors[field.id]}
          onChange={(value) => handleFieldChange(field.id, value)}
          primaryColor={form.theme.primary_color}
        />
      ))}

      <NavigationButtons
        isMultiStep={form.settings.is_multi_step}
        currentStep={currentStep}
        totalSteps={form.settings.steps.length}
        onPrev={() => setCurrentStep(s => s - 1)}
        onNext={() => handleNextStep()}
        onSubmit={() => handleSubmit()}
        submitText={form.settings.submit_button_text || 'Submit'}
        primaryColor={form.theme.primary_color}
      />
    </div>
  );
}
```

### 3. Field Renderer Component

A switch component that renders the correct input for each field type.

**File:** `src/components/form-renderer/FieldRenderer.tsx`

```typescript
interface FieldRendererProps {
  field: FormField;
  value: unknown;
  error?: string;
  onChange: (value: unknown) => void;
  primaryColor: string;
}

function FieldRenderer({ field, value, error, onChange, primaryColor }: FieldRendererProps) {
  // Render label + help text + input + error for every field
  return (
    <div className="field-wrapper">
      {field.type !== 'section_break' && field.type !== 'heading' && (
        <label>
          {field.label}
          {field.required && <span className="text-red-500">*</span>}
        </label>
      )}
      {field.description && <p className="help-text">{field.description}</p>}

      {renderInput(field, value, onChange, primaryColor)}

      {error && <p className="error-text">{error}</p>}
    </div>
  );
}

function renderInput(field: FormField, value: unknown, onChange, primaryColor: string) {
  switch (field.type) {
    case 'short_text':
      return <input type="text" value={value as string || ''} placeholder={field.placeholder} onChange={e => onChange(e.target.value)} />;
    case 'long_text':
      return <textarea value={value as string || ''} placeholder={field.placeholder} onChange={e => onChange(e.target.value)} />;
    case 'email':
      return <input type="email" value={value as string || ''} placeholder={field.placeholder} onChange={e => onChange(e.target.value)} />;
    case 'number':
      return <input type="number" value={value as number || ''} placeholder={field.placeholder} onChange={e => onChange(Number(e.target.value))} />;
    case 'phone':
      return <input type="tel" value={value as string || ''} placeholder={field.placeholder} onChange={e => onChange(e.target.value)} />;
    case 'url':
      return <input type="url" value={value as string || ''} placeholder={field.placeholder} onChange={e => onChange(e.target.value)} />;
    case 'date':
      return <input type="date" value={value as string || ''} onChange={e => onChange(e.target.value)} />;
    case 'select':
      return <SelectField field={field} value={value as string} onChange={onChange} />;
    case 'multi_select':
      return <MultiSelectField field={field} value={value as string[]} onChange={onChange} />;
    case 'checkbox':
      return <CheckboxGroupField field={field} value={value as string[]} onChange={onChange} primaryColor={primaryColor} />;
    case 'radio':
      return <RadioGroupField field={field} value={value as string} onChange={onChange} primaryColor={primaryColor} />;
    case 'file_upload':
      return <FileUploadField field={field} value={value} onChange={onChange} />;
    case 'rating':
      return <RatingField value={value as number} onChange={onChange} primaryColor={primaryColor} />;
    case 'scale':
      return <ScaleField field={field} value={value as number} onChange={onChange} primaryColor={primaryColor} />;
    case 'section_break':
      return <hr className="my-6 border-gray-200" />;
    case 'heading':
      return <h2 className="text-xl font-semibold">{field.label}</h2>;
    default:
      return null;
  }
}
```

### 4. Individual Field Components

Build a component for each complex field type:

**RatingField** — 5 stars, click to set rating:
```typescript
function RatingField({ value, onChange, primaryColor }: { value: number; onChange: (v: number) => void; primaryColor: string }) {
  return (
    <div className="flex gap-1">
      {[1, 2, 3, 4, 5].map(star => (
        <button
          key={star}
          type="button"
          onClick={() => onChange(star)}
          className="text-2xl"
          style={{ color: star <= (value || 0) ? primaryColor : '#D1D5DB' }}
        >
          ★
        </button>
      ))}
    </div>
  );
}
```

**ScaleField** — Numbered buttons from min to max:
```typescript
function ScaleField({ field, value, onChange, primaryColor }) {
  const min = field.validation?.min ?? 1;
  const max = field.validation?.max ?? 10;
  const numbers = Array.from({ length: max - min + 1 }, (_, i) => min + i);

  return (
    <div className="flex gap-2">
      {numbers.map(n => (
        <button
          key={n}
          type="button"
          onClick={() => onChange(n)}
          className="w-10 h-10 rounded-lg border text-sm font-medium"
          style={{
            backgroundColor: n === value ? primaryColor : 'white',
            color: n === value ? 'white' : '#374151',
            borderColor: n === value ? primaryColor : '#E5E7EB',
          }}
        >
          {n}
        </button>
      ))}
    </div>
  );
}
```

**FileUploadField** — Drag-and-drop zone with upload to Supabase Storage:
```typescript
function FileUploadField({ field, value, onChange }) {
  // Drag-and-drop zone
  // Accept types from field.validation.allowed_file_types or default to common types
  // Max size from field.validation.max_file_size or default 10MB
  // On file drop: upload to Supabase Storage, set value to storage URL
  // Show file name + size after upload, remove button
}
```

**SelectField** — Dropdown with options:
- Render as `<select>` with placeholder option "Select..."
- Options from `field.options[]`

**MultiSelectField** — Multi-select dropdown:
- Render as multi-select or checkboxes (based on option count)
- Value is `string[]`

**CheckboxGroupField** — Group of checkboxes:
- Render each option as a checkbox
- Value is `string[]` of checked options

**RadioGroupField** — Group of radio buttons:
- Render each option as a radio button
- Value is single `string`

### 5. Client-Side Validation

Validate all fields before allowing next step or submission.

**File:** `src/lib/validation.ts`

```typescript
interface ValidationResult {
  valid: boolean;
  errors: Record<string, string>;
}

function validateFields(fields: FormField[], data: Record<string, unknown>): ValidationResult {
  const errors: Record<string, string> = {};

  for (const field of fields) {
    const value = data[field.id];

    // Skip non-input fields
    if (field.type === 'section_break' || field.type === 'heading') continue;

    // Required check
    if (field.required && isEmpty(value)) {
      errors[field.id] = `${field.label} is required`;
      continue;
    }

    // Skip validation if empty and not required
    if (isEmpty(value)) continue;

    // Type-specific validation
    switch (field.type) {
      case 'email':
        if (!isValidEmail(value as string)) errors[field.id] = 'Please enter a valid email address';
        break;
      case 'url':
        if (!isValidUrl(value as string)) errors[field.id] = 'Please enter a valid URL';
        break;
      case 'number':
        if (field.validation?.min !== undefined && (value as number) < field.validation.min)
          errors[field.id] = `Minimum value is ${field.validation.min}`;
        if (field.validation?.max !== undefined && (value as number) > field.validation.max)
          errors[field.id] = `Maximum value is ${field.validation.max}`;
        break;
      case 'short_text':
      case 'long_text':
        if (field.validation?.min_length && (value as string).length < field.validation.min_length)
          errors[field.id] = `Minimum ${field.validation.min_length} characters`;
        if (field.validation?.max_length && (value as string).length > field.validation.max_length)
          errors[field.id] = `Maximum ${field.validation.max_length} characters`;
        if (field.validation?.pattern && !new RegExp(field.validation.pattern).test(value as string))
          errors[field.id] = 'Invalid format';
        break;
      case 'multi_select':
      case 'checkbox':
        // Min/max selections
        break;
      case 'file_upload':
        // File type and size validation happens at upload time
        break;
    }
  }

  return { valid: Object.keys(errors).length === 0, errors };
}
```

### 6. Multi-Step Navigation

For multi-step forms, render step navigation with progress.

**ProgressBar component:**
```typescript
function ProgressBar({ current, total, steps, primaryColor }: ProgressBarProps) {
  const percentage = ((current + 1) / total) * 100;

  return (
    <div>
      {/* Step labels */}
      <div className="flex justify-between mb-2">
        {steps.map((step, i) => (
          <span
            key={i}
            className={`text-sm ${i <= current ? 'font-semibold' : 'text-gray-400'}`}
            style={{ color: i <= current ? primaryColor : undefined }}
          >
            {step.title}
          </span>
        ))}
      </div>
      {/* Progress bar */}
      <div className="w-full h-2 bg-gray-200 rounded-full">
        <div
          className="h-full rounded-full transition-all"
          style={{ width: `${percentage}%`, backgroundColor: primaryColor }}
        />
      </div>
    </div>
  );
}
```

**Navigation flow:**
1. "Next" button validates current step fields → if valid, advance to next step
2. "Previous" button goes back (no validation needed)
3. Last step shows "Submit" button instead of "Next"
4. Step indicator shows which step is current

### 7. Conditional Field Visibility

Show/hide fields based on other fields' values.

**File:** `src/lib/conditionals.ts`

```typescript
function shouldShowField(field: FormField, formData: Record<string, unknown>): boolean {
  if (!field.conditional) return true;

  const { field_id, operator, value } = field.conditional.show_when;
  const actualValue = formData[field_id];

  switch (operator) {
    case 'equals':
      return String(actualValue) === value;
    case 'not_equals':
      return String(actualValue) !== value;
    case 'contains':
      return String(actualValue || '').includes(value);
    case 'not_empty':
      return actualValue !== undefined && actualValue !== null && actualValue !== '';
    default:
      return true;
  }
}
```

**Important:** Hidden fields should not be validated. Filter out hidden fields before validation.

### 8. Submission Saving

Save the respondent's answers to Commander Tables.

**Submission flow:**
1. User clicks "Submit"
2. Validate all fields across all steps
3. If validation fails: show errors, navigate to the step with the first error
4. If validation passes:
   - Collect all form data as `{ field_id: value }` map
   - Collect metadata: user_agent, referrer
   - POST to public edge function:
     ```typescript
     const res = await fetch(`${SUPABASE_URL}/functions/v1/form-public-operations`, {
       method: 'POST',
       headers: { 'Content-Type': 'application/json' },
       body: JSON.stringify({
         action: 'create_submission',
         data: {
           form_id: form.id,
           organization_id: form.organization_id,
           data: formData,
           metadata: {
             user_agent: navigator.userAgent,
             referrer: document.referrer,
             submitted_at_local: new Date().toISOString(),
           },
           status: 'complete',
         },
       }),
     });
     ```
5. On success: show success screen
6. On error: show error message, keep form data intact

### 9. Success Screen

After successful submission, show the configured success screen.

**If success_message is set:**
- Show a centered card with:
  - Checkmark icon (green circle with white check)
  - "Thank you!" heading
  - The custom success message
  - "Submit another response" link (resets the form)

**If redirect_url is set:**
- Redirect to the URL after a 2-second delay
- Show brief "Redirecting..." message

### 10. Partial Save (Multi-Step)

For multi-step forms, save progress as the user moves between steps.

**Implementation:**
- After each "Next" step, save current data to localStorage with key `form_partial_{form_id}`
- On form load, check localStorage for partial data and restore it
- On successful submission, clear localStorage
- On partial forms, create a `fb_submissions` record with status = 'partial'
- Partial submissions are visible in the admin inbox but marked differently

### 11. Form States

Handle all form states gracefully:

**Active form:** Normal rendering, accepts submissions.

**Closed form:**
- Show: "This form is no longer accepting responses"
- Style: grey background, no form fields

**Max submissions reached:**
- Check `submission_count >= max_submissions`
- Show: "This form has reached its maximum number of responses"

**Close date passed:**
- Check `close_date < now()`
- Show: "This form closed on [date]"

**Form not found (wrong slug):**
- Show: "Form not found" with a link back to the host site

**Requires login but user not authenticated:**
- Show: "Please sign in to fill out this form" with Clerk sign-in button

### 12. Form Page Design

The public form page should be clean and focused:

- Centered content (max-width: 640px on desktop)
- Form title large and bold
- Description in muted text below title
- Fields with generous spacing (24px between fields)
- Clean input styling with focus ring in primary color
- Error messages in red below the field
- Progress bar at the top for multi-step
- Submit button full-width, primary color background
- "Powered by WaymakerOS" subtle footer link (optional)

---

## Acceptance Criteria

- [ ] Public form route (`/f/:slug`) loads without authentication
- [ ] Active form renders all field types correctly
- [ ] Short text, long text, email, number, phone, URL inputs render and accept input
- [ ] Date picker renders and returns ISO date string
- [ ] Select dropdown renders with all options
- [ ] Multi-select renders and allows multiple selections
- [ ] Checkbox group renders all options, tracks checked state
- [ ] Radio group renders all options, allows single selection
- [ ] File upload zone accepts files, uploads to Storage, shows file name
- [ ] Rating field renders 5 clickable stars with primary color
- [ ] Scale field renders numbered buttons from min to max
- [ ] Section break renders as horizontal divider
- [ ] Heading field renders as section title
- [ ] Required field validation shows error message
- [ ] Email format validation works
- [ ] Number min/max validation works
- [ ] Text min/max length validation works
- [ ] Multi-step navigation: Next validates current step, Previous navigates back
- [ ] Progress bar shows correct step and percentage
- [ ] Conditional field visibility: fields show/hide based on other field values
- [ ] Hidden conditional fields are not validated
- [ ] Submission saves to fb_submissions with correct data map
- [ ] Success screen shows custom message or redirects to URL
- [ ] Partial save works for multi-step forms (localStorage)
- [ ] Closed form shows "no longer accepting responses" message
- [ ] Max submissions shows "reached maximum" message
- [ ] Form theming applies: primary color, background, font, logo
- [ ] Mobile responsive: form renders well on mobile (single column, touch-friendly inputs)
