## 2024-05-22 - Accessibility in Custom Portals
**Learning:** Custom portals overlaying the entire UI (like the Sound Consent modal) must explicitely use `role="dialog"` and `aria-modal="true"`. Without these, screen readers may not treat it as a trapping context, allowing focus to leak to the underlying page which is visually obscured.
**Action:** Always wrap full-screen overlays in a semantic container with appropriate roles and ensure a focus trap is implemented or implied.

## 2024-05-22 - Visual Artifacts in JSX
**Learning:** Stray text nodes (like "modal") can easily leak into the DOM if component logic isn't strictly wrapped in `{}` or if string literals are placed outside of props/children inadvertently.
**Action:** Double-check JSX render blocks for loose text when refactoring.
