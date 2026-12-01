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

## Frontend component and file-structure rules
- Do not put an entire feature screen, its data fetching, state management, form logic, and all UI sections into one large component file.
- Keep route/page entry points thin; use a feature-level content/container component to compose the screen.
- Split substantial UI sections into focused components with clear responsibilities (for example: selection panels, cards, form sections, status panels, and action bars).
- Keep API definitions and server-state hooks in the feature's api/ area; keep shared feature types in types/; keep validation schemas in schemas/; keep reusable feature UI under components/.
- Keep feature-specific constants and presentation metadata in dedicated files when they are reused or materially improve readability.
- Keep state and orchestration in a focused parent/editor or hook; pass typed values and callbacks into presentational child components. Avoid duplicating business logic across UI components.
- A component should own one cohesive UI responsibility. Split a file when it becomes difficult to scan, mixes unrelated sections, or makes reuse/testing awkward.
- Do not over-fragment: avoid creating tiny one-use components or files that add indirection without a meaningful boundary. Group tightly related markup and logic when that improves clarity.
- Follow existing feature folder conventions, naming style, shared UI primitives, responsive patterns, and design tokens. Inspect nearby implementations before styling.
- Avoid decorative borders or shadows when the design does not call for them.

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
- Do not add success toasts to Add to Cart unless explicitly requested; the project preference is to keep that behavior without a toast (commented implementation may be retained if requested).

## Safety and reporting
- Preserve user changes already present in the working tree.
- No destructive commands or database writes without explicit authorization.
- No migrations against a database without explicit approval.
- No commit or push unless the user asks.
- Never report a test/build/check as passing based only on documentation or a previous session; distinguish recorded historical results from checks run in the current task.
