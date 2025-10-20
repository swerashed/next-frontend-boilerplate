# PROVIDERS DIRECTORY

Contains app-wide providers (state management, theming, API context, etc.).

Examples:
  - store.ts
  - RTQQueryProvider.ts
  - ThemeProvider.ts

Rules:
- Providers should wrap the root layout or page where their context is needed.
- Do not mix unrelated contexts in the same file.
- Keep configuration and initialization logic isolated.
