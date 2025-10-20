# SCOPE COMPONENTS

This folder contains **small, single-use components** that belong to a specific parent component.

Examples:
  - ProductFormFields.tsx (used only inside ProductForm.tsx)
  - UserAvatarBadge.tsx (used only in one specific view)
  - ChartLegend.tsx (used only in one dashboard chart)

Purpose:
→ To keep small, context-specific UI elements organized without polluting /common or /dashboard.

Rules:
- These components should not be reused globally.
- Keep them minimal and specific to their parent’s logic or layout.
- Co-locate related styles and props definitions.
- If a scoped component becomes reusable across multiple places, promote it to /common.
