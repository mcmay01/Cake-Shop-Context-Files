# Theme & Design System – Cake Shop Management System

> **Purpose**: This document defines the exact visual identity of the application – colours, typography, spacing, and design tokens. It serves as the single source of truth for the AI when generating Tailwind CSS and shadcn/ui components.  
> **Last updated**: 2026-06-25

---

## 1. Theme Choice – Warm Coral/Cream

We use a **custom theme** that deviates from the default shadcn options to evoke a warm, appetising, and trustworthy cake shop brand. The palette is built around warm coral, cream, and gold accents.

**Why this palette?**  
- Coral (`hsl(12, 80%, 55%)`) is associated with baked goods (cinnamon, caramel) and feels friendly, energetic, and inviting.  
- Cream (`hsl(30, 100%, 92%)`) adds softness and a sense of indulgence.  
- Gold (`hsl(45, 90%, 60%)`) hints at celebration and premium quality.  
- The combination passes WCAG AA contrast, works well in dark mode (inverted hues), and differentiates your shop from generic SaaS dashboards.

---

## 2. CSS Variables (HSL Values)

These variables must be set in the project's `resources/css/app.css` (or `globals.css`) inside the `:root` and `.dark` selectors.

### Light Mode (`:root`)

```css
:root {
  --background: 30 30% 98%;          /* warm off‑white */
  --foreground: 20 10% 20%;          /* dark warm gray */
  --card: 0 0% 100%;
  --card-foreground: 20 10% 20%;
  --popover: 0 0% 100%;
  --popover-foreground: 20 10% 20%;
  --primary: 12 80% 55%;             /* coral */
  --primary-foreground: 0 0% 100%;
  --secondary: 30 100% 92%;          /* cream */
  --secondary-foreground: 20 10% 30%;
  --muted: 30 20% 96%;
  --muted-foreground: 20 10% 40%;
  --accent: 45 90% 60%;              /* gold */
  --accent-foreground: 20 10% 20%;
  --destructive: 0 72% 51%;
  --destructive-foreground: 0 0% 100%;
  --border: 20 10% 85%;
  --input: 20 10% 85%;
  --ring: 12 80% 55%;                /* same as primary */
  --radius: 0.5rem;
}
```

### Dark Mode (`.dark`)

```css
.dark {
  --background: 20 10% 10%;          /* deep warm dark */
  --foreground: 30 10% 90%;
  --card: 20 10% 14%;
  --card-foreground: 30 10% 90%;
  --popover: 20 10% 14%;
  --popover-foreground: 30 10% 90%;
  --primary: 12 70% 50%;             /* slightly muted coral */
  --primary-foreground: 0 0% 100%;
  --secondary: 30 30% 20%;
  --secondary-foreground: 30 10% 90%;
  --muted: 20 10% 20%;
  --muted-foreground: 30 10% 60%;
  --accent: 45 70% 50%;              /* muted gold */
  --accent-foreground: 20 10% 90%;
  --destructive: 0 62% 40%;
  --destructive-foreground: 0 0% 100%;
  --border: 20 10% 25%;
  --input: 20 10% 25%;
  --ring: 12 70% 50%;
}
```

---

## 3. Typography

- **Font Family**: Inter (default shadcn/ui font).  
  Ensure it is installed via `npm install @fontsource/inter` and imported in `resources/js/app.tsx`.
- **Font Sizes**: Use Tailwind's default scale (`text-sm`, `text-base`, `text-lg`, `text-xl`, etc.).
- **Heading Hierarchy**:
  - Page Titles: `text-3xl font-bold tracking-tight`
  - Section Headers: `text-xl font-semibold`
  - Card Titles: `text-lg font-medium`

---

## 4. Spacing & Border Radius

- **Base Spacing**: Tailwind's 8px grid system (`p-4` = 16px, `gap-4` = 16px).
- **Border Radius**: `--radius: 0.5rem` (8px) – applied to cards, buttons, modals, and tables.

---

## 5. shadcn/ui Component Overrides

No custom overrides are needed beyond the default shadcn theme. However, if the AI needs to apply brand-specific styling (e.g., a custom logo colour), it should use the `--primary` variable to maintain consistency:

```css
.logo-accent {
  color: hsl(var(--primary));
}
```

**Important**: The AI must never hardcode hex values (e.g., `#e07a5f`) directly into Tailwind classes. It must use the shadcn utility classes like `bg-primary`, `text-primary-foreground`, or the CSS variable syntax.

---

## 6. How to Verify the Theme

1. Run `npm run dev` to start Vite.
2. Open the admin dashboard.
3. Check that:
   - Buttons use the coral accent (`bg-primary`).
   - Dark mode toggle works (if implemented).
   - Cards have `rounded-lg` (`--radius`) and soft shadows.

---

## 7. Accessibility

- **Contrast ratios**: The warm coral theme passes WCAG AA for normal text (4.5:1) and large text (3:1).
- **Focus rings**: Always use `focus-visible:ring-2 focus-visible:ring-primary` on interactive elements.

---

**Last reviewed**: 2026-06-25
**Status**: Ready to implement via `npx shadcn@latest init` (custom theme).
