## 2024-05-22 - Contact Form Accessibility & UX
**Learning:** Forms using `react-hook-form` and `framer-motion` need explicit `aria-label`s when visual labels are missing (using placeholders). Also, async submission handling (awaiting promises) is crucial for accurate `isSubmitting` state to provide visual feedback (disabled button, "Sending..." text).
**Action:** Always check `onSubmit` handlers to ensure they return promises if they trigger async actions, and ensure all inputs have accessible labels even if hidden visually.
