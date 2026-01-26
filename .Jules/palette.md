## 2025-02-18 - Framer Motion & Playwright Visibility
**Learning:** Elements using Framer Motion with `initial={{ scale: 0 }}` and a delay trigger Playwright's `to_be_visible` timeout if it's too short.
**Action:** Use `timeout` option in `expect(locator).to_be_visible(timeout=15000)` or wait for animation completion when testing animated entry components.
