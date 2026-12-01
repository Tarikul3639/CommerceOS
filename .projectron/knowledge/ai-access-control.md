# AI Access Control

## Scope

The first AI access-control implementation is role/actor based and global to the current CommerceOS application. The current Prisma schema has staff roles (SUPER_ADMIN, ADMIN, MANAGER, EMPLOYEE) and separate Customer/guest AI actors; it does not currently define a Store model or store tenancy relation. Store-specific policies and per-user overrides are therefore not implemented in this phase.

## Persistence

- Prisma model: AIAccessPolicy in backend/prisma/models/system-settings.prisma.
- Table: ai_access_policies.
- Stable IDs: STAFF:<ROLE>, CUSTOMER:ALL, and GUEST:ALL.
- Actor types: STAFF, CUSTOMER, GUEST.
- Each policy stores an enabled boolean.
- AIAccessPolicyService creates missing default rows lazily. Defaults are enabled to preserve the existing availability of AI endpoints until an administrator changes them.
- Migration: backend/prisma/migrations/20261201110000_add_ai_access_policies/.
- The migration was created but was not applied to any database during implementation.

## Backend structure

- backend/src/modules/ai/access/strategies/ai-access.strategy.ts: maps trusted request actors to policy identities and defines defaults.
- backend/src/modules/ai/access/services/ai-access-policy.service.ts: reads, initializes, and updates persisted policies.
- backend/src/modules/ai/access/services/ai-access-resolver.service.ts: rejects AI use when the resolved policy is disabled.
- backend/src/modules/ai/access/services/ai-access.service.ts: Admin-facing list/update use cases.
- backend/src/modules/ai/access/controllers/ai-access.controller.ts: GET/PATCH /settings/ai/access, guarded by SETTING_READ/SETTING_UPDATE.
- backend/src/modules/ai/access/access.module.ts: access module composition.
- AIModule imports AIAccessModule.

The resolver is enforced before model inference:
- All chat streams (staff, customer, and guest) pass through StreamChatService.
- Staff generate-text and generate-object endpoints explicitly resolve the staff context and check access before generation.
- Provider metadata listing is not blocked because it does not invoke model inference.

## Admin UI

The existing Settings → AI page includes an AI access control section:
- Staff role toggles: Super Admin, Admin, Manager, Employee.
- Storefront toggles: Customers and Guests.
- Uses SETTING_READ for viewing and SETTING_UPDATE for editing.
- Admin API cache tag: AIAccessPolicies.

## Knowledge policy

No knowledge restrictions were added in this phase. Knowledge behavior remains unchanged and is explicitly deferred to the next implementation phase.
