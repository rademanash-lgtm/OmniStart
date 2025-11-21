# OmniStart Design Guidelines

## Design Approach

**Selected Approach:** Design System with SaaS Product Inspiration

Drawing from modern productivity platforms like Linear, Notion, and Stripe Dashboard. Focus on clarity, professionalism, and efficient workflows suitable for business planning tasks.

**Key Principles:**
- Professional credibility - inspire trust in business planning capabilities
- Information clarity - complex business data must be scannable
- Efficient workflows - minimize friction in form completion and navigation
- Polished simplicity - clean aesthetic without sacrificing functionality

---

## Typography System

**Font Stack:**
- Primary: Inter (Google Fonts) - body text, forms, data display
- Display: Plus Jakarta Sans (Google Fonts) - headings, hero sections, CTAs

**Hierarchy:**
- Hero Headings: text-5xl lg:text-6xl font-bold (Plus Jakarta Sans)
- Section Headings: text-3xl lg:text-4xl font-bold
- Card Titles: text-xl font-semibold
- Body Text: text-base leading-relaxed (Inter)
- Secondary Text: text-sm
- Helper Text: text-xs

---

## Layout System

**Spacing Primitives:**
Core units: 2, 4, 6, 8, 12, 16, 24 (e.g., p-4, gap-8, mb-12)

**Container Strategy:**
- Marketing/Auth pages: max-w-7xl mx-auto px-4
- Dashboard content: max-w-6xl mx-auto px-6
- Forms: max-w-2xl mx-auto
- Cards/Panels: rounded-lg with p-6 or p-8

**Grid Patterns:**
- Dashboard project grid: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6
- Feature displays: grid-cols-1 lg:grid-cols-2 gap-8
- Subscription tiers: grid-cols-1 md:grid-cols-2 gap-6

---

## Component Library

### Authentication Pages (Login/Register)
**Layout:** Centered card on subtle gradient background
- Split-screen approach: Left side with brand message/value prop, right side with form (lg:grid-cols-2)
- Card: max-w-md, p-8, rounded-xl, shadow-lg
- Form inputs: Full-width, h-12, rounded-lg, mb-4
- Social auth buttons: Icon + text, full-width, h-12, mb-3
- Primary CTA: Full-width, h-12, rounded-lg, font-semibold

### Dashboard
**Layout:** Sidebar + main content area
- Left sidebar: Fixed, w-64, full-height navigation (mobile: collapsible overlay)
- Top bar: Sticky, h-16, with user avatar, notifications, quick actions
- Main content: Padded container with project cards grid
- Project cards: Rounded-lg, p-6, hover:shadow-lg transition, includes title, timestamp, industry badge, quick actions
- Empty state: Centered, max-w-md, with illustration placeholder and prominent "Create Project" CTA

### New Project Form
**Layout:** Multi-step wizard or single scrollable form
- Progress indicator: Top-fixed or sidebar showing form sections
- Form sections: Well-spaced with mb-12 between major sections
- Input groups: Label (text-sm font-medium mb-2) + Input/Select (h-12 rounded-lg)
- Industry selector: Button grid or segmented control
- Budget input: Number input with currency symbol, formatted display
- Goals textarea: min-h-32, rounded-lg
- Action bar: Sticky bottom with "Save Draft" (secondary) and "Generate Plan" (primary) buttons

### Results Page
**Layout:** Document-style with sidebar navigation
- Sticky sidebar TOC: Business Plan sections, Marketing, Sales, Code Templates
- Main content area: max-w-4xl, prose-style formatting
- Section headers: Clear hierarchy with text-2xl font-bold mb-6
- Generated content: Cards with rounded-lg, p-6, mb-6 for each section
- Action buttons: Export PDF, Save to Projects, Edit Parameters
- Code templates: Syntax-highlighted blocks with copy button

### Subscription/Pricing
**Layout:** Two-column card comparison
- Cards: Equal height, rounded-xl, p-8, hover:scale-105 transition
- Popular badge: Absolute positioned, top-right, rounded-full, px-4 py-1
- Price display: text-5xl font-bold with /month text-base
- Feature list: Checkmark icons, space-y-3, text-base
- CTA buttons: Full-width, h-12, rounded-lg at card bottom

---

## Navigation Patterns

**Top Navigation (Pre-Auth):**
- Horizontal nav bar, h-16
- Logo left, nav links center, CTA buttons right
- Sticky with subtle shadow on scroll

**Dashboard Navigation:**
- Vertical sidebar with icon + label items
- Active state: Distinct background treatment
- Sections: Projects, New Project, Billing, Settings
- User profile at bottom with avatar + name

---

## Form Components

**Input Fields:**
- Consistent height: h-12
- Border treatment with focus states
- Label positioning: Above input with mb-2
- Error states: Red border + helper text below
- Required indicators: Asterisk in label

**Buttons:**
- Primary: h-12, px-8, rounded-lg, font-semibold
- Secondary: h-12, px-6, rounded-lg, outlined variant
- Icon buttons: w-10 h-10, rounded-lg for compact actions

**Select Dropdowns:**
- Match input height: h-12
- Custom chevron icon
- Rounded-lg border

---

## Data Display

**Project Cards:**
- Clear visual hierarchy: Title → Meta → Actions
- Industry badge: Rounded-full, px-3 py-1, text-xs
- Timestamp: text-sm, muted treatment
- Hover state: Subtle elevation change

**Business Plan Sections:**
- Numbered or icon-based section markers
- Generous spacing between sections: mb-12
- Subsections with indentation: pl-6

**Statistics/Metrics:**
- Large numbers: text-4xl font-bold
- Label: text-sm below number
- Grid layout: 3-4 columns on desktop

---

## Animations

**Minimal, purposeful motion:**
- Card hover: Subtle scale or shadow transition (200ms)
- Page transitions: Fade in content (300ms)
- Loading states: Spinner or skeleton screens
- No distracting scroll-triggered animations

---

## Images

**Hero Section (Marketing/Landing):**
Yes - include a hero image showing business professionals collaborating or dashboard screenshots
- Placement: Right side of split hero or background with overlay
- Treatment: Subtle blur or gradient overlay for text readability
- Buttons over images: Backdrop blur, semi-transparent background

**Dashboard:**
- Empty state illustrations: Friendly, simple line art
- Project thumbnails: Optional user-uploaded or auto-generated icons

**Results Page:**
- Chart/graph placeholders for financial forecasts
- Infographic-style visualizations for marketing strategies

---

## Responsive Behavior

**Breakpoints:**
- Mobile: Single column, stacked navigation, full-width cards
- Tablet (md): 2-column grids, visible sidebar
- Desktop (lg): 3-column grids, expanded sidebar, side-by-side layouts

**Mobile Optimizations:**
- Hamburger menu for navigation
- Bottom action bars for primary CTAs
- Simplified form layouts with full-width inputs
- Collapsible sections for long content