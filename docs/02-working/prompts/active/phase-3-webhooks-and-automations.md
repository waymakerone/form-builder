---
sync:
  type: doc
  layer: Custom Form Builder
build:
  status: todo
  phase: 3
  priority: P0
  depends_on: ["phase-2-public-renderer"]
  started_at: null
  completed_at: null
---

# Phase 3: Webhooks & Automations

**Goal:** Post-submission automations — configure webhooks per form, deliver submission data to external URLs, send email notifications to form owners, auto-create Contacts from email fields, and set up automation rules via Commander Automations.

**PRD Reference:** `docs/01-planning/product-requirements/form-builder-prd.md` — Phase 3

---

## What to Build

### 1. Automations Page

Create an automations configuration page for each form.

**Route:** `/forms/:id/automations` — accessible from the form builder top bar.

**Layout:**
- Header: "Automations for [Form Title]"
- Sections (vertical stack of cards):
  1. Webhook Triggers
  2. Email Notifications
  3. Contact Creation
  4. Automation Rules

Each section is a collapsible card with enable/disable toggle.

### 2. Webhook Configuration

Configure one or more webhooks that fire on form submission.

**Webhook list (within the Automations page):**
- Each webhook shows: URL (truncated), status (active/paused), last triggered date
- "Add Webhook" button
- Edit/delete per webhook

**Webhook settings modal:**
```typescript
interface WebhookConfig {
  id: string;
  form_id: string;
  url: string;                    // POST target URL
  headers: Record<string, string>; // Custom headers (e.g., Authorization)
  events: ('submission.created' | 'submission.updated')[];
  is_active: boolean;
  secret?: string;                // HMAC secret for signature verification
  created_at: string;
}
```

**Webhook form fields:**
- URL (text input, required, validated as URL)
- Custom Headers (key-value pairs, add/remove rows)
- Events (checkboxes: "New Submission", "Updated Submission")
- Secret (text input, optional — for signing webhook payloads)
- Active toggle

**Storage:** Store webhook configs in the form's `settings` jsonb:
```typescript
settings: {
  // ...existing settings
  webhooks: WebhookConfig[]
}
```

Or create a separate table if needed for delivery tracking:
```sql
-- Optional: if webhook delivery log is needed
CREATE TABLE fb_webhook_deliveries (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  form_id uuid NOT NULL REFERENCES fb_forms(id),
  webhook_url text NOT NULL,
  event text NOT NULL,
  submission_id uuid REFERENCES fb_submissions(id),
  status text NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'success', 'failed')),
  response_status integer,
  response_body text,
  attempts integer NOT NULL DEFAULT 0,
  next_retry_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now()
);
```

### 3. Webhook Delivery

Fire webhooks when a submission is created.

**Delivery flow (in the public edge function, after submission is saved):**

```typescript
// After saving submission to fb_submissions
async function fireWebhooks(form: Form, submission: Submission) {
  const webhooks = form.settings.webhooks?.filter(w => w.is_active) || [];

  for (const webhook of webhooks) {
    if (!webhook.events.includes('submission.created')) continue;

    const payload = {
      event: 'submission.created',
      form_id: form.id,
      form_title: form.title,
      submission_id: submission.id,
      data: submission.data,
      metadata: submission.metadata,
      submitted_at: submission.created_at,
    };

    // Add HMAC signature if secret is configured
    const headers: Record<string, string> = {
      'Content-Type': 'application/json',
      ...webhook.headers,
    };
    if (webhook.secret) {
      const signature = await hmacSign(JSON.stringify(payload), webhook.secret);
      headers['X-Webhook-Signature'] = signature;
    }

    try {
      const res = await fetch(webhook.url, {
        method: 'POST',
        headers,
        body: JSON.stringify(payload),
      });

      // Log delivery (if using delivery table)
      await logWebhookDelivery({
        form_id: form.id,
        webhook_url: webhook.url,
        event: 'submission.created',
        submission_id: submission.id,
        status: res.ok ? 'success' : 'failed',
        response_status: res.status,
        attempts: 1,
      });
    } catch (error) {
      // Log failed delivery
      await logWebhookDelivery({
        form_id: form.id,
        webhook_url: webhook.url,
        event: 'submission.created',
        submission_id: submission.id,
        status: 'failed',
        response_status: 0,
        attempts: 1,
        next_retry_at: new Date(Date.now() + 5 * 60 * 1000), // Retry in 5 min
      });
    }
  }
}
```

**Using Commander Connections pattern:**
Alternatively, use the existing `connection-webhook-receiver` edge function:
```typescript
await fetch(`${SUPABASE_URL}/functions/v1/connection-webhook-receiver`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${serviceRoleKey}`,
  },
  body: JSON.stringify({
    action: 'deliver',
    data: {
      connection_id: webhook.id,
      payload: submissionPayload,
    },
  }),
});
```

### 4. Webhook Delivery Log

Show webhook delivery history for debugging.

**Delivery log (within Automations page, under Webhooks section):**
- Table: webhook URL, event, submission ID (linked), status (success/failed badge), response code, timestamp
- Filter by status: all, success, failed
- "Retry" button on failed deliveries
- Last 50 deliveries shown

### 5. Email Notifications

Send email to the form owner when a new submission arrives.

**Configuration (within Automations page):**
- Enable/disable toggle
- Notification email addresses (comma-separated, default from form settings)
- Email subject template: "New submission: {form_title}" (editable)
- Include submission data in email body (toggle)

**Email delivery via Commander Email:**
```typescript
async function sendSubmissionNotification(form: Form, submission: Submission) {
  if (!form.settings.notifications_email) return;

  const emailAddresses = form.settings.notifications_email.split(',').map(e => e.trim());

  // Build a human-readable summary of the submission
  const summary = form.fields
    .filter(f => f.type !== 'section_break' && f.type !== 'heading')
    .map(f => `${f.label}: ${formatValue(submission.data[f.id], f.type)}`)
    .join('\n');

  for (const email of emailAddresses) {
    await fetch(`${SUPABASE_URL}/functions/v1/commander-email-send`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${serviceRoleKey}`,
      },
      body: JSON.stringify({
        action: 'send',
        data: {
          to: email,
          subject: `New submission: ${form.title}`,
          body: `You have a new submission for "${form.title}".\n\n${summary}\n\nView all submissions: ${APP_URL}/forms/${form.id}/submissions`,
        },
      }),
    });
  }
}
```

### 6. Submission Confirmation Email

Optionally send a confirmation email to the respondent after they submit.

**Configuration (within Automations page):**
- Enable/disable toggle: "Send confirmation email to respondent"
- Email field mapping: select which form field contains the respondent's email
- Subject template: "Thank you for your submission" (editable)
- Body template: customisable message with form title, submission reference

**Requirements:**
- Only works if the form has an `email` type field
- Respondent's email extracted from submission data using the mapped field

```typescript
async function sendConfirmationEmail(form: Form, submission: Submission) {
  const emailFieldId = form.settings.confirmation_email_field_id;
  if (!emailFieldId) return;

  const respondentEmail = submission.data[emailFieldId] as string;
  if (!respondentEmail) return;

  await fetch(`${SUPABASE_URL}/functions/v1/commander-email-send`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${serviceRoleKey}`,
    },
    body: JSON.stringify({
      action: 'send',
      data: {
        to: respondentEmail,
        subject: `Thank you for your submission — ${form.title}`,
        body: `Your response to "${form.title}" has been received. Thank you for your time.`,
      },
    }),
  });
}
```

### 7. Contact Auto-Creation

Automatically create a Commander Contact when a form with an email field is submitted.

**Configuration (within Automations page):**
- Enable/disable toggle: "Auto-create contact from submissions"
- Field mappings:
  - Email field → Contact email (required)
  - Name field → Contact name (optional)
  - Phone field → Contact phone (optional)
  - Company field → Contact company (optional)

**Contact creation via Commander Contacts:**
```typescript
async function createContactFromSubmission(form: Form, submission: Submission, mappings: ContactMappings) {
  const email = submission.data[mappings.email_field_id] as string;
  if (!email) return;

  const contactData: Record<string, unknown> = {
    email,
    source: `form:${form.slug}`,
  };
  if (mappings.name_field_id) contactData.name = submission.data[mappings.name_field_id];
  if (mappings.phone_field_id) contactData.phone = submission.data[mappings.phone_field_id];
  if (mappings.company_field_id) contactData.company = submission.data[mappings.company_field_id];

  // Check for existing contact with same email first
  const existing = await fetch(`${SUPABASE_URL}/functions/v1/commander-table-operations`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${serviceRoleKey}`,
    },
    body: JSON.stringify({
      action: 'query',
      data: { table: 'contacts', filters: { email } },
    }),
  });

  const existingContacts = await existing.json();
  if (existingContacts.length > 0) {
    // Contact already exists — optionally update, or skip
    return;
  }

  // Create new contact
  await fetch(`${SUPABASE_URL}/functions/v1/commander-table-operations`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${serviceRoleKey}`,
    },
    body: JSON.stringify({
      action: 'insert',
      data: { table: 'contacts', record: contactData },
    }),
  });
}
```

### 8. Automation Rules

Simple if/then rules that trigger actions based on submission field values.

**Configuration (within Automations page):**
- "Add Rule" button
- Each rule:
  - **Condition:** When field [dropdown] [operator] [value]
  - **Action:** Send email to [address] / Fire webhook to [URL] / Create contact
  - Active toggle per rule

**Rule interface:**
```typescript
interface AutomationRule {
  id: string;
  condition: {
    field_id: string;
    operator: 'equals' | 'not_equals' | 'contains' | 'greater_than' | 'less_than';
    value: string;
  };
  action: {
    type: 'send_email' | 'fire_webhook' | 'create_contact';
    config: Record<string, string>; // email address, webhook URL, etc.
  };
  is_active: boolean;
}
```

**Execution flow (in edge function, after submission):**
```typescript
async function executeAutomationRules(form: Form, submission: Submission) {
  const rules = form.settings.automation_rules?.filter(r => r.is_active) || [];

  for (const rule of rules) {
    const fieldValue = submission.data[rule.condition.field_id];
    const matches = evaluateCondition(fieldValue, rule.condition.operator, rule.condition.value);

    if (matches) {
      switch (rule.action.type) {
        case 'send_email':
          await sendAutomationEmail(rule.action.config.to, form, submission);
          break;
        case 'fire_webhook':
          await fireWebhookUrl(rule.action.config.url, form, submission);
          break;
        case 'create_contact':
          await createContactFromSubmission(form, submission, rule.action.config);
          break;
      }
    }
  }
}
```

### 9. Edge Function Updates

Update the `form-public-operations` edge function (or create a new `form-automations` function) to handle post-submission triggers.

**Submission flow with automations:**
1. Validate and save submission → fb_submissions
2. Increment fb_forms.submission_count
3. Fire webhooks (async, don't block response)
4. Send owner notification email (async)
5. Send respondent confirmation email (async)
6. Create contact (async)
7. Execute automation rules (async)
8. Return success to respondent

**Important:** All post-submission actions should be async (fire-and-forget or use a queue). The respondent should see the success screen immediately. Automation failures should not affect the submission.

---

## Acceptance Criteria

- [ ] Automations page loads for each form with all 4 sections
- [ ] Webhook configuration: add, edit, delete webhooks with URL and headers
- [ ] Webhook fires on new submission with correct payload
- [ ] Webhook payload includes form_id, form_title, submission_id, data, metadata
- [ ] HMAC signature included when secret is configured
- [ ] Webhook delivery log shows success/failed status with response codes
- [ ] Failed webhook retry button works
- [ ] Email notification sent to form owner on new submission
- [ ] Notification email includes human-readable submission summary
- [ ] Multiple notification email addresses supported (comma-separated)
- [ ] Confirmation email sent to respondent when enabled and email field mapped
- [ ] Contact auto-creation creates a Commander Contact from submission email
- [ ] Contact field mappings work (name, phone, company in addition to email)
- [ ] Duplicate contact check prevents duplicate creation
- [ ] Automation rules: condition evaluation works for all operators
- [ ] Automation rule actions execute correctly (email, webhook, contact)
- [ ] Post-submission automations do not block the success response
- [ ] Automation failures are logged but do not affect submission status
- [ ] Enable/disable toggles work for each automation section
