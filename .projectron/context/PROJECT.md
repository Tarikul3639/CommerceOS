# CommerceOS

## Overview
CommerceOS is a multi-application commerce platform maintained in the workspace at `/home/tarikul3639/Desktop/CommerceOS`. The workspace contains a NestJS backend, a Next.js admin application, a Next.js storefront, and shared project documentation.

## Project identity
- Project ID: bb35b0d3-e720-4bbb-9252-05e93925788d
- Project root: /home/tarikul3639/Desktop/CommerceOS
- Persistent Projectron context: .projectron/

## Goals
- Build and maintain a modular commerce platform with clear domain boundaries.
- Keep backend business logic independent from delivery mechanisms and external providers.
- Maintain consistent checkout, payment, order, inventory, discount, notification, and storefront workflows.
- Preserve clean, understandable file structure and document architectural decisions.

## Delivery order
1. Complete and verify the backend, prioritizing the checkout lifecycle.
2. Complete the Admin workflows that depend on the backend, including abandoned-checkout management.
3. Complete and verify Storefront integration.
4. Keep project documentation and Projectron context aligned with verified implementation.

## Important constraints and working preferences
- Load this persistent project context before inspecting or changing project source code.
- Inspect existing code and architecture before proposing or creating files.
- Work incrementally, one bounded module or concern at a time.
- Preserve unrelated and pre-existing working-tree changes.
- Do not apply database migrations, perform destructive operations, commit, or push unless explicitly requested.
- Do not claim tests, builds, migrations, or runtime checks passed unless they were actually run and their results observed.
- Context-first behavior is a workflow preference; it cannot be technically guaranteed for every AI client.
- When architecture or implementation changes, update the relevant project documentation and this persistent context where appropriate.
