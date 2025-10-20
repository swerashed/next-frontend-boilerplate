# LIB DIRECTORY

Contains shared libraries or helpers that rely on external dependencies
(e.g., Axios, Prisma, NextAuth, etc.).

Examples:
  - fetcher.ts (Axios instance)
  - prisma.ts (Prisma client)
  - auth.ts (JWT or token parser)

Rules:
- Can depend on third-party libraries.
- Should not include UI or business logic.
- Used by services, hooks, or providers.
