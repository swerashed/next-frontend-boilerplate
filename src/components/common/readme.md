# COMMON COMPONENTS

This folder contains **generic, reusable UI components** that can be used throughout the entire application.

Examples:
  - Button.tsx
  - Input.tsx
  - Modal.tsx
  - Select.tsx
  - Spinner.tsx

Purpose:
→ To build a consistent design system across the app.

Rules:
- Each component must be reusable and not tied to any specific page or feature.
- Keep styles generic and customizable through props.
- Define prop types using TypeScript interfaces.
- Avoid direct API calls — handle data outside these components.
- Use React Hook
