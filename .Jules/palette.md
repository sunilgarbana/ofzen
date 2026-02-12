## 2026-02-12 - [Fix Mobile Menu Accessibility]
**Learning:** Found critical accessibility issue where interactive elements (mobile menu toggle) were implemented as divs with onClick, lacking keyboard support and screen reader context.
**Action:** Replace such instances with semantic <button> elements, ensuring type="button", proper ARIA labels (aria-label, aria-expanded, aria-controls), and visible focus states (focus-visible).
