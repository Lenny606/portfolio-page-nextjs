## 2024-05-21 - Form Accessibility and Feedback
**Learning:** Hidden labels rely on placeholders which disappear on focus, hurting memory-impaired users. Always ensure `aria-label` is present if visual labels are absent. Async forms must visually indicate "busy" states to prevent double-submission and reassure users.
**Action:** Use `aria-label` on all "minimalist" inputs and always tie submit button state to `isSubmitting`.

## 2024-05-24 - Testing with Persistent Modals
**Learning:** Components that use complex `localStorage` logic (like consent + timestamp) to show/hide modals can block automated UI tests. Simply setting one key might not be enough if the logic involves time checks.
**Action:** When testing, fully inspect the storage logic and pre-seed all necessary keys (e.g., `musicConsent` AND `consentTime`) to reliably bypass these interruptions.
