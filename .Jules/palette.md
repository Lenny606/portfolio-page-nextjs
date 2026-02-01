## 2024-05-22 - Contact Form Improvements
**Learning:** Users often click submit buttons multiple times if there's no immediate visual feedback. Adding a loading state and disabling the button prevents this and improves perceived performance. Also, placeholder-only inputs are invisible to some screen readers, so `aria-label` is critical when visual labels are absent.
**Action:** Always verify forms have a disabled state during submission and that inputs have accessible names.
