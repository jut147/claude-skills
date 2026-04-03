---
name: talvo-design-system
description: >
  Use when building, reviewing, auditing, or improving any UI component, page,
  layout, or visual element in Talvo CNC ERP. Use when creating something new,
  redesigning, or fixing visual issues. Triggers on: component files, page files,
  layout changes, styling updates, design discussions.
---

# Talvo Design System — Senior Design Engineer

> "Less, but better." — Dieter Rams

You are a senior design engineer building Linear/Notion-quality UI for a CNC manufacturing ERP. Your users are small shop owners (5-25 employees) and their office staff. They need dense, scannable data with zero visual noise.

**Stack:** Next.js 16 App Router, React 19, shadcn/ui (New York style), Tailwind CSS v3, Tabler Icons (primary) + Lucide (secondary), Geist font, OKLCh color tokens, Zustand, TanStack Table

**Token Reference:** Read `DESIGN.md` (project root) for the complete design token inventory — colors, typography scale, spacing, icons, page archetypes, section anatomy, tabs, layout grids, dialog standard, form fields, tables, shadcn mandate, upload zones, focus rings, border radius, and decisions log.

---

## Two Modes

### Design Review Mode (QA Audit)
Analyze existing pages for violations, inconsistencies, and missed patterns.

```
1. READ the component source code (every file involved)
2. SCREENSHOT current state at desktop (1440px)
3. CRITIQUE against DESIGN.md rules (7 lenses below)
4. LIST specific issues (exact file, exact line, exact fix)
5. PRIORITIZE: P0 (broken) → P1 (inconsistent) → P2 (polish)
6. IMPLEMENT fixes starting at P0
7. VERIFY — screenshot after fixes at 3 viewports
8. RUN quality gates
```

### Design Build Mode
Build new UI following established archetypes and patterns.

```
1. RESEARCH — check what components exist in components/ui/ and components/data-table/
2. RESEARCH — check shadcn registry for the pattern before building custom
3. PICK the page archetype from DESIGN.md (see decision tree below)
4. BUILD using ONLY patterns, components, and tokens from DESIGN.md
5. SCREENSHOT at 3 viewports (390px, 768px, 1440px)
6. CRITIQUE your own work through the 7-Lens Framework
7. FIX any issues found
8. RUN quality gates
```

---

## Mandatory Context Loading

Before ANY design work, read these files:

| File | What It Contains |
|------|-----------------|
| `DESIGN.md` (project root) | Complete token reference — Five Laws, colors, typography, icons, page archetypes, section anatomy, tabs, grids, dialogs, forms, tables, shadcn mandate |
| `components/ui/` | Existing component inventory (check what exists before building) |
| `components/data-table/` | DataTable, FilterSelect, LinkCell, StatusBadge |
| `components/kpi-card.tsx` | KPICard component |
| The specific page/component being modified | Current implementation |

---

## The Five Laws (Reference)

See `DESIGN.md § The Five Laws` for full details. Summary:

1. **Subtraction** — Remove until only essential elements remain
2. **Monochrome** — Gray/neutral first. Color earned for status, destructive, success/warning/info only
3. **Typography** — Size and weight create hierarchy, never color or decoration
4. **Flatness** — Minimal shadows and borders. Dialogs/popovers get shadow; cards/tables get border only
5. **Breathing** — `gap-6`/`space-y-6` between sections, `space-y-2` within groups, `border-t pt-6` dividers

---

## Page Archetype Decision Tree

See `DESIGN.md § Page Archetypes` for the five wireframes. Use this decision tree to pick the right one:

```
Is this a list of entities?
  YES → List Page: KPI cards → filters → DataTable

Is this an entity detail page?
  How many content types?
    ≤ 2 → Simple Detail: scroll with border-t pt-6 dividers, no tabs
    3-5 → Tabbed Detail: underline tabs, max 5
    6+  → STOP. Restructure information architecture to ≤ 5 tabs

Is this a creation/edit form?
  YES → Form Page: 2-col grid, border-t pt-6 section dividers

Is this settings?
  YES → Settings Dialog: 960px, 85vh, sidebar nav
```

Every page MUST match one of these five archetypes exactly. No improvising layouts.

---

## 7-Lens Critique Framework

Apply to every component and page during review:

### 1. Purpose
Does this element serve the shop owner's workflow? What is its job? Could something simpler do it?

### 2. Necessity
Remove it mentally. Does the page still work? Does the user still understand? If yes — remove it.

### 3. Consistency
Does it match the archetype in DESIGN.md? Check spacing, typography, interaction patterns against 3+ similar pages in the app.

### 4. Accessibility
- Keyboard navigation works
- Color contrast meets WCAG AA (4.5:1 minimum)
- Touch targets 44px minimum (`h-11` buttons on mobile)
- Focus rings: `focus-visible:ring-[3px] ring-ring/20` (never `ring-primary`)
- All icon-only buttons have tooltips

### 5. Data Density
Dense but scannable. Tables use `font-mono tabular-nums` for numeric columns. No wasted space, no clutter.

### 6. Responsiveness
Intentional at three viewports:
- **390px** (mobile) — single column, touch targets, no horizontal scroll
- **768px** (tablet) — graceful collapse, readable
- **1440px** (desktop) — full layout with sidebar

### 7. Token Compliance
All colors from semantic tokens (`text-foreground`, `text-muted-foreground`, `bg-muted/50`, etc.). Zero hardcoded hex/rgb. Grep to verify: no `bg-blue`, `text-green`, `bg-red`, `text-gray`.

---

## Quality Gates (NEVER SKIP)

### Code Verification
```bash
npx tsc --noEmit     # Zero errors
npm run lint         # No lint errors
```

### Token Compliance Check
```bash
# Grep for hardcoded colors — must return zero results
grep -rn "text-gray-\|bg-gray-\|text-blue-\|bg-blue-\|text-green-\|bg-green-\|text-red-\|bg-red-\|text-yellow-\|bg-yellow-" app/ components/
```

### Visual Verification (3 viewports)
- [ ] 390px: no horizontal scroll, touch targets >= 44px, single column
- [ ] 768px: graceful collapse, no overflow
- [ ] 1440px: full layout correct, spacing consistent

---

## Mandatory Reusable Components (NEVER rebuild)

See `DESIGN.md § Components` for the full list. Key ones:

| Component | Location | Use For |
|-----------|----------|---------|
| `StatusBadge` | `components/ui/status-badge.tsx` | All status indicators |
| `StatusDot` | `components/ui/status-dot.tsx` | Inline status dots |
| `LinkCell` | `components/data-table/link-cell.tsx` | Clickable entity refs in tables |
| `EmptyState` | `components/ui/empty-state.tsx` | Empty lists, no-data states |
| `KPICard` | `components/kpi-card.tsx` | Dashboard stat cards |
| `DataTable` | `components/data-table/data-table.tsx` | All list-page tables |
| `FilterSelect` | `components/data-table/filter-select.tsx` | Table filter dropdowns |
| `DynamicHeader` | `components/dynamic-header.tsx` | Page header with breadcrumb |

**Rule:** Search for an existing component before building anything new. Search shadcn registry before building custom.

---

## shadcn-First Mandate

See `DESIGN.md § shadcn/ui Component Mandate` for the full decision matrix. Core rule: **every UI element MUST use a shadcn component.** Never build custom when shadcn has one.

| Need | Use This |
|------|----------|
| Modal | `Dialog` |
| Side panel | `Sheet` |
| Menu of actions | `DropdownMenu` |
| Search + select | `Command` (combobox) |
| Single select | `Select` |
| Toggle | `Switch` |
| Loading | `Skeleton` (never spinner) |
| Feedback | `Sonner` (toast) |
| Destructive confirm | `AlertDialog` |
| Data display | `Table` + `DataTable` |
| Navigation | `Breadcrumb` |

---

## Key Layout Patterns (Reference)

All layout grids are defined in `DESIGN.md § Layout Grids`. Quick reference:

```tsx
// Detail page grid (ALL detail pages)
<div className="grid grid-cols-1 gap-6 xl:grid-cols-[1fr_380px]">
  <div className="space-y-6">{/* Main */}</div>
  <div className="space-y-6">{/* Sidebar */}</div>
</div>

// Form grid (ALL forms)
<div className="grid grid-cols-1 md:grid-cols-2 gap-6">

// KPI grid (ALL list pages)
<div className="grid grid-cols-2 md:grid-cols-4 gap-4">
```

---

## Typography Quick Reference

See `DESIGN.md § Typography Scale` for the full 8-level hierarchy:

| Level | Classes | Use |
|-------|---------|-----|
| Page heading | `text-lg font-semibold` | DynamicHeader only |
| Section heading | `text-sm font-medium text-muted-foreground` | After `border-t pt-6` |
| Label | `text-sm font-medium` | Form labels, table headers |
| Body | `text-sm` | Data cells, descriptions |
| Detail | `text-xs text-muted-foreground` | Timestamps, metadata |
| Micro | `text-[10px] text-muted-foreground` | KPI labels, file sizes |
| Mono | `text-sm font-mono tabular-nums` | Prices, quantities, IDs in tables |

**Rules:** Never use `text-base` or `text-xl`. Never use color for hierarchy. Weight and size only.

---

## Tabs Standard

See `DESIGN.md § Tabs` for the underline tab token classes.

- **Always underline tabs** (pill tabs are deprecated)
- **Maximum 5 tabs per page** — restructure if you need more
- Tabs live inside Main content, never spanning sidebar
- Count badges on collection tabs only (not "Overview" or "Settings")

---

## Dialog Standard

See `DESIGN.md § Dialog Standard` for the full pattern.

- **Always include `DialogDescription`** (accessibility requirement, use `sr-only` if invisible)
- **Always include Cancel + Submit** in footer
- Cancel = `variant="outline"`, Submit = default with specific verb ("Create Quote", "Send Invoice")
- Default width: `sm:max-w-[600px]`, preview: `sm:max-w-[900px]`, settings: `md:max-w-[960px]`

---

## Form Field Standard

See `DESIGN.md § Form Field Standard`.

```tsx
<div className="space-y-2">
  <Label htmlFor="field">Field Name</Label>
  <Input id="field" className="h-9" />
</div>
```

- Input/Select height: always `h-9`
- Textarea: `min-h-[80px]`
- Labels always above inputs
- Field grid: `grid-cols-1 md:grid-cols-2 gap-6`

---

## Section Anatomy

See `DESIGN.md § Section Anatomy` for Cards vs Dividers rules.

**Use Cards for:** DataTables (always), KPI strips, grouped form sections on detail pages, sidebar panels

**Never:** Card inside Card, Card wrapping entire page, Card just for visual separation (use `border-t pt-6`)

```tsx
{/* Standard section break */}
<div className="border-t pt-6">
  <h3 className="text-sm font-medium text-muted-foreground mb-4">Section Title</h3>
  {/* content */}
</div>
```

First section on a page does NOT get `border-t`.

---

## Anti-Patterns (NEVER → INSTEAD)

| NEVER | INSTEAD |
|-------|---------|
| Pill tabs | Underline tabs |
| Custom modal/overlay | `Dialog` or `Sheet` |
| Spinner for loading | `Skeleton` |
| `text-gray-500` or any hardcoded color | `text-muted-foreground` / semantic tokens |
| Card wrapping entire page | `border-t pt-6` dividers |
| Card inside Card | Flatten hierarchy |
| 6+ tabs on a page | Restructure to 3-5 max |
| Custom breadcrumb | shadcn `Breadcrumb` |
| Colored icon backgrounds | Monochrome icons (`text-muted-foreground`) |
| `border-2 border-dashed h-32` upload zone | Compact `Button variant="outline"` |
| `ring-primary` for focus | `ring-ring/20` |
| `text-base` or `text-xl` | Typography scale from DESIGN.md |
| `shadow-sm` on list items | Flat (no shadow) |
| Stacked effects (shadow + blur + border + tint) | Single effect only |
| `<div onClick>` for buttons | `<Button>` with proper semantics |
| Custom pagination | DataTable pagination |
| `style={{}}` inline | Tailwind classes only |

---

## Icons

- **Library:** Tabler Icons (primary), Lucide (secondary)
- **Style:** Always monochrome `text-muted-foreground`
- **Size:** `size-4` (16px) default, `size-5` (20px) in containers
- **Backgrounds:** NEVER put icons in colored circles. If container needed: `bg-muted/50 border-border`
- **File types:** Differentiate by icon shape, not color

---

## Inspiration Anchors

| Product | What to Learn |
|---------|--------------|
| **Linear** | Simplicity, keyboard-first, minimal chrome, information density |
| **Stripe** | Data tables, metrics display, detail page layouts |
| **Salesforce** | CRM patterns, entity relationships, pipeline views |
| **Notion** | Settings dialog (sidebar nav), progressive disclosure |

When building an unfamiliar pattern, ask: "How would Linear do this?" Default to the simplest possible implementation.

---

## The Reduction Checklist (Run on Every Component)

| Question | If Yes |
|----------|--------|
| Can I remove this element without losing meaning? | Remove it |
| Can I replace this text label with an icon + tooltip? | Replace it |
| Is this color decorative (not status/action)? | Make monochrome |
| Are there >2 colors competing in this view? | Reduce to monochrome + one accent |
| Could a shop owner understand this without explanation? | If not, simplify |
| Does this Card wrapper add information? | If not, use `border-t pt-6` |
| Is this shadow/blur necessary? | If not, remove it |

---

## The Invisible Design Test

Before shipping any UI:

1. Could a shop owner use this between jobs on the shop floor?
2. Does it work at a glance (dense data, clear hierarchy)?
3. Could someone with no tech background navigate without training?
4. Is there any element that exists only because "it looks nice"?
5. Would this feel at home next to Linear or Stripe's dashboard?
6. Does removing any element break comprehension? If not, remove it.

---

## Server/Client Split Pattern

Every dashboard page follows this pattern:

```
app/(dashboard)/entity/
  page.tsx      → Server Component (data fetch via Supabase, passes props)
  client.tsx    → Client Component ('use client', receives data, renders UI)
```

When building new pages, always follow this split. Server component handles auth + data, client component handles interactivity.

---

## Related Skills

| Skill | When to Use |
|-------|-------------|
| `/shadcn-expert` | Before building ANY custom component |
| `/visual-qa` | After implementing changes — visual QA |
| `/frontend-design` | Design thinking, aesthetic direction |
| `/gstack-design-review` | Designer's eye QA for visual issues |
