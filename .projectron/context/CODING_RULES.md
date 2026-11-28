# Coding Rules

## General
- Preserve established architecture, naming, and module conventions.
- Inspect nearby implementations and tests before creating, moving, or deleting files.
- Keep changes focused; avoid unrelated refactors.
- Prefer clear, cohesive files and explicit dependency boundaries over ambiguous catch-all folders.
- Add or update tests for behavior changes.
- Run relevant typecheck, build, lint, and tests before reporting completion; state exactly what was run.
- Keep comments useful: explain intent, invariants, or non-obvious decisions rather than restating code.
- Update architecture docs and Projectron context when a meaningful design or workflow changes.

## Architecture rules
- Keep business logic out of controllers, route handlers, webhook transport handlers, and UI components.
- Controllers/webhook handlers are inbound adapters: validate/translate input and delegate to application services/use cases.
- External provider SDKs belong in infrastructure adapters and must be hidden behind provider-neutral contracts.
- Do not place provider-specific implementation in generic payment application contracts.
- Keep checkout-specific settlement and order-creation orchestration in the Checkouts module.
- Do not create placeholder provider integrations and imply they are functional.

## CommerceOS workflow rules
- Work backend-first, then Admin, then Storefront, following the current roadmap.
- Use TanStack Query for server-state fetching/mutations where the existing application conventions call for it; inspect the current implementation before introducing another state layer.
- Preserve SEO-sensitive server rendering in the storefront; do not move all data loading to client-only queries without a deliberate requirement.
- Inspect existing UI components, tokens, and responsive patterns before styling.
- Avoid adding decorative borders or shadows when the design does not call for them.
- Do not add success toasts to Add to Cart unless explicitly requested; the project preference is to keep that behavior without a toast (commented implementation may be retained if requested).

## Safety and reporting
- Preserve user changes already present in the working tree.
- No destructive commands or database writes without explicit authorization.
- No migrations against a database without explicit approval.
- No commit or push unless the user asks.
- Never report a test/build/check as passing based only on documentation or a previous session; distinguish recorded historical results from checks run in the current task.
