# LAYOUT COMPONENTS

This folder contains components that are part of the **global layout structure** of the app.

Examples:
  - Navbar.tsx
  - Sidebar.tsx
  - Footer.tsx
  - Header.tsx
  - LayoutWrapper.tsx

Purpose:
→ To manage consistent UI patterns and layout structures used across pages.

Rules:
- Layout components should not contain business logic.
- Keep them focused on presentation and structure.
- Import reusable UI from /common when needed (e.g., <Button /> from common).
- Typically used inside layout.tsx files under /app.
