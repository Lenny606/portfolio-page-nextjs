## 2025-10-18 - Contact Form Accessibility & Feedback
**Learning:** The project relies on placeholders instead of visible labels for forms. This requires manual `aria-label` addition to ensure accessibility.
**Action:** Always check form inputs for `aria-label` if visible labels are missing.

**Learning:** Broken utility classes in `globals.css` (commented out) can lead to inconsistent UI.
**Action:** Prefer explicit Tailwind utility strings in components for stability unless a robust design system is established.
