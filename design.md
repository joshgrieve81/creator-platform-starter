# Kajabi Design System

> **Status:** In progress — derived from initial screenshot coverage. See [Screenshot Coverage Notes](#screenshot-coverage-notes) for gaps.
>
> **Purpose:** This document defines Kajabi's design language, component behavior, accessibility requirements, and interaction principles. It is the reference point for designers, engineers, and AI tools contributing to the Kajabi interface.

---

## Table of Contents

1. [Principles](#principles)
2. [Accessibility](#accessibility)
3. [Typography](#typography)
4. [Color](#color)
5. [Spacing & Layout](#spacing--layout)
6. [Components](#components)
7. [Interaction Patterns](#interaction-patterns)
8. [Empty & Loading States](#empty--loading-states)
9. [Content & Copy](#content--copy)
10. [Screenshot Coverage Notes](#screenshot-coverage-notes)
11. [Contributing](#contributing)

---

## Principles

These principles should guide every design and engineering decision made on the Kajabi platform. When in doubt, return to these.

**Professional creator first**
Kajabi serves serious, professional creators — coaches, course builders, membership site owners — who run real businesses on the platform. The interface should feel capable, trustworthy, and built for someone whose income depends on it.

**Reliability over delight**
A creator's business runs on Kajabi. Launch-day failures, confusing error states, or unpredictable behavior are not UX inconveniences — they are business emergencies. Reliability and clear feedback take priority over animation and novelty.

**Clarity at high-stakes moments**
Creators are most active during launches, email sends, course publishes, funnel activations, and payment setups. These are high-pressure moments. The interface must be especially fast, clear, and forgiving under that pressure.

**Honest status**
Never hide what is happening. Every loading state, error, confirmation, and empty state should be specific and plain-English. "Something went wrong" is not a message — it is an abdication. Kajabi should always tell creators exactly what happened and what to do next.

**Power without clutter**
Kajabi is a full-stack platform. The design challenge is making a powerful feature set feel approachable without dumbing it down. Progressive disclosure — showing core actions first, advanced options on demand — is the primary tool for managing this tension.

---

## Accessibility

Accessibility is not a checklist. It is a quality standard. Every Kajabi component ships accessible or it does not ship.

### Announcements & Status Communication

- **Toasts and validation messages must be announced to assistive technologies.** Use `role="alert"` or `aria-live="polite"` on toast containers so screen readers announce new messages without requiring focus to move. Use `aria-live="assertive"` only for errors requiring immediate attention — do not use it for success confirmations, as it interrupts the user's current context.
- **Do not communicate status with color alone.** Pair all status pills, badges, and indicators with explicit text labels. A "Published" pill must read "Published" — not rely on green color alone to convey meaning. This applies across all Kajabi surfaces: publish states, email send status, payment status, automation health, product visibility, and analytics trend indicators.

### Focus Management

- All interactive elements must be reachable and operable via keyboard.
- Focus must be visible at all times. Do not suppress the browser's default focus ring without providing an equivalent visible replacement.
- When a modal or drawer opens, move focus to the first interactive element inside it. When it closes, return focus to the trigger that opened it.
- Destructive confirmation dialogs must trap focus until the user makes a choice or dismisses.

### Semantic Structure

- Use landmark elements (`main`, `nav`, `aside`, `header`, `footer`) to define page regions.
- Headings must follow a logical hierarchy (`h1` → `h2` → `h3`). Do not skip levels for visual sizing — use CSS instead.
- Icon-only buttons must have an accessible label via `aria-label` or visually hidden text.
- Form fields must have associated `<label>` elements. Do not use `placeholder` as a substitute for a label.

### Color Contrast

- Body text: minimum 4.5:1 contrast ratio against its background (WCAG AA).
- Large text and UI components (buttons, input borders): minimum 3:1.
- Disabled states are exempt but should still be perceivable.
- Test contrast across all Kajabi themes and admin shell color modes.

---

## Typography

> ⚠️ *To be completed once typography tokens are extracted from full editor and settings screenshots.*

### Principles

- Type should feel professional and confident — Kajabi is a premium platform for serious creators.
- Size communicates hierarchy. Weight communicates importance. Do not use both simultaneously to avoid visual noise.
- Line length for body text should be constrained to 60–75 characters for readability. Do not let copy span full-width containers inside the admin shell.

### Scale (Placeholder — to be confirmed from design files)

| Role | Size | Weight | Usage |
|---|---|---|---|
| Display | 32px | 600 | Page titles, empty state headings |
| Heading 1 | 24px | 600 | Section headings, dashboard module titles |
| Heading 2 | 18px | 500 | Card headings, drawer titles, modal headings |
| Body | 14px | 400 | Default body copy, form labels, list content |
| Small | 12px | 400 | Metadata, captions, helper text |
| Micro | 11px | 500 | Uppercase labels, status pills, table headers |

---

## Color

> ⚠️ *To be completed once full token set is extracted from design files.*

### Principles

- Color communicates meaning, not decoration.
- Kajabi's status colors (green = success/active, red = error/failed, yellow = warning/pending, blue = informational) must be consistent across every surface in the admin shell, editors, and customer-facing pages.
- Never use status colors for non-status purposes — do not use green for a decorative "new" badge unless it specifically means active or successful.
- Every color token should have a semantic name, not a value name. Use `color-success` not `color-green`.

### Status Colors (Placeholder — to be confirmed from design files)

| Token | Kajabi Usage |
|---|---|
| `color-success` | Published, active product, completed automation, paid transaction |
| `color-error` | Failed payment, invalid form field, broken automation, error toast |
| `color-warning` | Draft, pending, expiring offer, automation paused |
| `color-info` | Tips, onboarding nudges, informational banners |
| `color-neutral` | Archived, inactive, disabled, unpublished |

### Pairing Rule

Every status color must be paired with a text label. See [Accessibility — Announcements & Status Communication](#announcements--status-communication).

---

## Spacing & Layout

> ⚠️ *To be completed once spacing scale is extracted from design files.*

### Principles

- Use a consistent spacing scale. Do not use arbitrary pixel values.
- The Kajabi admin shell uses a persistent left navigation rail. Content areas should account for this rail at all viewport sizes.
- Cards, panels, and modals should use generous internal padding — Kajabi's interface is dense with features, and whitespace helps creators orient quickly.
- Content containers should have a maximum width that prevents line lengths from becoming unreadable at large viewports, particularly in the page builder and email composer.

### Responsive Behavior

- The Kajabi admin shell must be usable on tablet and large mobile viewports, even if the full experience is desktop-optimized.
- Creators check their analytics, revenue dashboards, and email stats from their phones. These views must be mobile-usable.
- Touch targets must be at minimum 44×44px (iOS) / 48×48dp (Android).
- Drawers and modals should be full-screen on mobile viewports.

---

## Components

> ⚠️ *Full component specs to be completed as screenshot coverage expands. Stubs below define expected behavior for known Kajabi components.*

### Toast / Notification

- **Placement:** Bottom-right on desktop. Bottom-center on mobile.
- **Duration:** Auto-dismiss after 4 seconds for success. Persistent (manual dismiss required) for errors.
- **Variants:** Success, Error, Warning, Info.
- **Accessibility:** Must use `role="alert"` or `aria-live`. Must pair status with text, not color alone. Must include a visible dismiss button.
- **Copy pattern:** Lead with what happened. "Email sent to 2,847 contacts" not "Success." "Course publish failed — check your video upload and try again" not "Error."

### Status Pill / Badge

- **Variants:** Published, Draft, Scheduled, Active, Inactive, Archived, Failed, Pending, Paused.
- **Rule:** Always include text label. Color is additive, not the primary signal.
- **Size:** Micro typography (11px, uppercase, medium weight).
- **Applies to:** Products, courses, email campaigns, sequences, automations, offers, pages, funnels.

### Destructive Confirmation Dialog

- **Trigger:** Required before any destructive action — delete product, remove contact, unpublish course, cancel automation, archive offer.
- **Copy pattern:** Be specific about what will be lost. "Delete Introduction to Copywriting? Your 47 enrolled students will lose access immediately." not "Are you sure?"
- **Focus:** Trap focus within the dialog. Default focus to the cancel button, not the destructive action.
- **Keyboard:** `Escape` must dismiss without executing the action.

### Empty States

- Every empty state must include: a clear heading, one sentence of context, and a single primary action.
- Do not use empty states as a place for marketing copy or feature promotion. Be direct.
- Example: "No courses yet. Create your first course to start selling." + "Create course" button.
- Kajabi-specific surfaces requiring defined empty states: Products list, Contacts list, Email campaigns, Automations, Funnels, Media library, Analytics (no data / insufficient data).

### Form Validation

- Validate on blur (when a field loses focus), not on keystroke.
- Show inline error messages directly below the relevant field, not in a summary at the top.
- Error messages must be specific. "Email address is required" not "Invalid input."
- Associate error messages with their field using `aria-describedby`.
- Required fields should be marked clearly — do not rely solely on an asterisk without a legend.

### Row-Level Actions (Tables & Lists)

- Actions on individual rows (edit, duplicate, archive, delete) should appear in a contextual menu triggered by a `•••` or kebab button on hover/focus.
- Destructive actions (delete, archive) must be visually separated within the menu — placed last and styled in the error color.
- Do not surface destructive actions as primary buttons in table rows.

---

## Interaction Patterns

### Loading States

- Use skeleton screens for page-level and list-level loading — they reduce perceived load time and prevent layout shift.
- Use a spinner only for in-place, component-level async actions (e.g. a button that triggers a save or publish).
- Buttons that trigger async actions should enter a loading state and be disabled after the first click to prevent double-submission.
- Long-running Kajabi operations (video processing, contact import, email send to large lists, automation publishing) must show a progress indicator with a step count or estimated time. Never show an indefinite spinner for an operation taking more than 3 seconds.

### Destructive Actions

- Destructive actions must be visually distinct — styled with the error color, never as the default primary button style.
- Always require a confirmation step. Never execute a destructive action on a single click.
- State clearly what will be affected. If enrolled students will lose course access, or a contact segment will be permanently removed, say so explicitly in the confirmation.

### Saving & Autosave

- Kajabi's editors (page builder, email composer, course lesson editor) should autosave and display a visible, non-intrusive save indicator ("Saved" with a timestamp or "All changes saved").
- Forms with explicit save actions should disable the save button when no unsaved changes exist, and re-enable it when changes are detected.
- If a creator navigates away from an editor with unsaved changes, prompt them before leaving. This is especially critical in the funnel builder and email composer where work can be significant.

### Drag and Drop

- All drag-and-drop interactions (reordering course lessons, funnel steps, email sections, automation workflow nodes) must have a keyboard-accessible alternative.
- Provide visible drag handles. Do not rely on the entire row being draggable without a clear affordance.
- Show a drop target indicator while dragging — highlight the insertion point so creators can see exactly where the item will land.

---

## Empty & Loading States

Empty and loading states are frequently the first thing a new Kajabi creator sees. They should orient, not overwhelm.

### Rules

- Every list, table, and dashboard widget must have a defined empty state.
- Every async data-fetching surface must have a defined loading state.
- Empty states should explain the context and offer a direct next action — not just an illustration and a vague headline.
- Loading skeletons should match the approximate shape of the content they are replacing.

### Kajabi Surfaces Requiring Documented States

| Surface | Empty State Needed | Loading State Needed |
|---|---|---|
| Products / Courses list | ✓ | ✓ |
| Contacts list | ✓ | ✓ |
| Email campaigns list | ✓ | ✓ |
| Automations list | ✓ | ✓ |
| Funnels list | ✓ | ✓ |
| Media library | ✓ | ✓ |
| Analytics dashboard | ✓ (no data) | ✓ |
| Revenue dashboard | ✓ (no sales) | ✓ |
| Transaction history | ✓ | ✓ |
| Sequence detail | ✓ (no emails in sequence) | ✓ |

---

## Content & Copy

### Voice

- Direct and professional. Kajabi serves serious creators who are running businesses — treat them as capable adults.
- Address the creator as "you." Write in second person.
- Use plain language. "Contacts" not "leads." "Students" not "end users." "Course" when it's a course, "product" when it's a broader offer.
- Avoid platform jargon in error states and confirmations. A creator under launch pressure does not want to decode internal terminology.

### Error Messages

- Lead with what happened. Follow with what to do.
- Be specific about the cause when possible.
- **Good:** "Video upload failed. Files must be under 4GB. Try compressing your video before uploading."
- **Bad:** "Upload error. Please try again."

### Confirmation Messages

- Confirm what happened from the creator's perspective, not what the system did internally.
- **Good:** "Email sent to 2,847 contacts."
- **Bad:** "Operation completed successfully."

### Destructive Confirmation Copy

- Name the specific thing being deleted or removed.
- State the consequence if it is significant and non-obvious.
- **Good:** "Delete Introduction to Copywriting? Your 47 enrolled students will lose access immediately."
- **Bad:** "Are you sure you want to delete this?"

### Onboarding & Empty State Copy

- Be specific about what to do first, not why the feature is great.
- **Good:** "No automations yet. Create your first automation to send emails when a student enrolls."
- **Bad:** "Automations are a powerful way to grow your business. Get started today!"

---

## Screenshot Coverage Notes

> This design system was derived from available Kajabi screenshots. Coverage is partial. Do not treat undocumented areas as having no design system — treat them as gaps to fill.

### Covered

- Dashboard / home
- Admin shell / navigation
- Products / courses and AI product / course creation
- Website / pages / templates
- Funnel onboarding, template selection, creation modal, and builder canvas
- Email campaigns, sequence detail, and template gallery
- Automations list, workflow canvas, and configuration drawer
- Analytics dashboards, metric cards, reports, tooltips
- Media library empty / upload states
- Creator Studio promotional page

### Gaps — Capture for Future Refinement

**Contacts / CRM**
Contact list, contact detail, tags, segments, imports.

**Commerce**
Offers, coupons, checkout, transactions, subscriptions, failed payments.

**Full Editors**
Page builder, email composer, course lesson editor, checkout editor.

**Settings**
Billing, domains, integrations, team permissions, notifications.

**Interaction States**
Loading skeletons, inline validation errors, dropdown menus, row-level action menus, destructive confirmation dialogs, success and error toasts in context.

**Customer-Facing Experience**
Checkout page, member library, course player, login and signup.

---

## Contributing

When adding to this document:

- Add new components under [Components](#components) with the same structure: trigger, variants, behavior, copy pattern.
- Add new color tokens under [Color](#color) with a semantic name and a Kajabi-specific usage example.
- Update [Screenshot Coverage Notes](#screenshot-coverage-notes) when new surfaces are documented — move items from Gaps to Covered.
- Flag anything that contradicts an existing rule with a `> ⚠️ Conflict:` callout and a note about which rule takes precedence, so conflicts are resolved deliberately rather than silently overwritten.
- All accessibility rules are non-negotiable. Do not add exceptions without a documented rationale reviewed by the team.
