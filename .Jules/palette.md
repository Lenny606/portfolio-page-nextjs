## 2025-05-20 - Accessible Forms without Visible Labels
**Learning:** This project uses minimalistic forms with placeholders instead of visible labels. This creates an accessibility gap.
**Action:** Always add `aria-label` matching the placeholder, and ensure `aria-invalid` and `aria-describedby` are used to link error messages to inputs, preserving the visual design while ensuring accessibility.
