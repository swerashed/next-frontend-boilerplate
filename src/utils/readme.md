# UTILS DIRECTORY

Contains pure utility functions that have NO external dependencies
and NO direct interaction with APIs or UI.

Examples:
  - formatDate.ts
  - debounce.ts
  - slugify.ts

Rules:
- Functions here should be small and reusable across the app.
- No imports from React, Next.js, or services.
- Keep them pure (no side effects).
