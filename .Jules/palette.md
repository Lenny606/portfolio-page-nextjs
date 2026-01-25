## 2024-05-23 - Async Handlers for Form Submission
**Learning:** `react-hook-form`'s `isSubmitting` state only remains true if the `onSubmit` handler returns a Promise. If the handler is synchronous (or fires-and-forgets an async function), `isSubmitting` flips back to false immediately, rendering loading states useless.
**Action:** Always ensure `onSubmit` handlers are `async` and `await` any async operations (like API calls or email sending) to properly maintain loading states for UX feedback.
