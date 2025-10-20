# COMPONENTS DIRECTORY

Contains all reusable and scoped UI components.

Subfolders:
  /common   → Generic UI components (Button, Input, Modal)
  /layout   → Layout-related components (Navbar, Sidebar)
  /dashboard → Dashboard-specific UI components
  /scope    → Small, single-use components tied to one parent component

Rules:
- File names: kebab-case (e.g., user-card.tsx)
- Component names: PascalCase (e.g., UserCard)
- Define prop types using TypeScript interfaces.
- Keep components focused — one responsibility per component.
