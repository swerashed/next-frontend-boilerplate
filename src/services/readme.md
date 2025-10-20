# SERVICES DIRECTORY

This folder contains all the business logic, separated by domain.
Each domain (auth, user, product, etc.) should have its own folder.

Example structure:
  /auth
    login.ts
    logout.ts
    register.ts
    index.ts

Rules:
- Keep each function small and focused.
- All service functions should handle API interaction, not UI logic.
- Use Axios or RTK Query to make API calls.
- Never import components or hooks here.
- Return clean, typed data or throw errors.

Purpose:
→ Acts as the "use case" layer connecting frontend UI to API or backend logic.
