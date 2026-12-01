# AI provider architecture

Updated: 2026-12-01

## Application contracts and strategy resolution
- Application-owned contracts: `backend/src/modules/ai/contracts/ai-provider.interface.ts` and `ai-provider.tokens.ts`.
- `AIProviderRegistry` injects the `AI_PROVIDER_ADAPTERS` collection, indexes adapters by provider ID, rejects duplicate registrations at construction, and provides strict `get`/`getAll` lookup.
- `AIProviderFactory.resolveActiveModel()` asks `AIConfigurationService` for the configured provider/model, resolves that exact adapter from the registry, and returns `{ providerId, modelId, model }`. It never silently falls back to another provider.
- Factory/registry unit tests cover provider lookup/listing, missing adapters, duplicate registrations, configured model resolution, and no-fallback behavior.

## AI tool and request-context contracts
- `backend/src/modules/ai/contracts/ai-tool.interface.ts` contains CommerceOS authorization metadata only: audience (`public`, `customer`, `staff`), side-effect classification, required staff permissions, allowed request channels, store-scope requirement, and explicit-confirmation requirement.
- Executable tools use the official AI SDK v7 `tool({ description, inputSchema, execute })` helper and return native `ToolSet` values. Do not introduce a parallel custom executable-tool abstraction or `inputValidator` wrapper.
- Tool schemas use Zod `inputSchema` definitions; Zod is a direct backend dependency because tool schemas import it directly.
- `backend/src/modules/ai/context/ai-request-context.interface.ts` models guest, authenticated customer, and authenticated staff actors, plus optional trusted store metadata and request channel.
- `AIContextFactory` normalizes and freezes request context. `AIContextService` is the application-facing API and is registered/exported by `AIModule`.
- The context factory accepts only trusted server-adapter input. Controllers must source the principal from the relevant JWT guard (never request body/model arguments). Store metadata remains optional until a trusted store resolver exists; no synthetic store ID is assigned.
- Customer identity currently contains only the verified customer ID; staff identity contains verified user ID and role. Emails and other unnecessary personal data are not copied into AI context.
- Factory/service tests cover guest/customer/staff context, trusted store copying, immutability, default channel, and invalid blank identifiers.

## AI tool registry and factory
- `backend/src/modules/ai/tools/registry/ai-tool.registry.ts` is the central catalog of domain tool providers. It currently registers `StoreTools`; future Product/Order/Customer/Cart providers should be added here only after their native SDK tool definitions exist.
- Each provider implements `getTools(context)` and returns an AI SDK native `ToolSet`. Domain providers own their schemas, descriptions, and execute-time authorization.
- `backend/src/modules/ai/tools/registry/ai-tool.factory.ts` materializes a fresh `ToolSet` for each trusted `AIRequestContext`, merging provider outputs and rejecting invalid or duplicate tool names rather than silently overwriting definitions.
- The factory never caches tool sets. Domain tools may capture request context in execute closures; caching could leak one customer's identity/store context into another request.
- Both registry and factory are registered/exported from `AIModule`. Unit tests cover provider registration, immutable provider list, aggregation, trusted-context forwarding, per-request isolation, duplicate-name rejection, and invalid-name rejection.
- `StreamChatService.execute(request, context)` resolves the active model, materializes request-scoped tools through `AIToolFactory`, and passes them to `streamText()` with a bounded five-step tool loop (`stepCountIs(5)`).
- The authenticated Admin `AIController` exposes `POST /ai/chat`, derives the staff principal from `@CurrentUser()` populated by `UserJwtAuthGuard`, creates an `admin` channel context through `AIContextService`, and passes that trusted context to the chat service.
- `CustomerAIController` exposes `POST /ai/customer/chat` behind `CustomerJwtAuthGuard`. It derives customer identity only from `@CurrentCustomer('id')`, creates a `storefront` context, and never accepts customer identity from the body or model arguments.
- `PublicAIController` exposes `POST /ai/public/chat` without customer authentication. It always creates an anonymous guest context on the `storefront` channel; the authorization service consequently permits only public tools.
- All three controllers share `StreamChatService` and the same native SDK streaming response handling. Both storefront controllers set no-cache/no-buffer headers before piping the text stream.
- Only `StoreTools` is currently registered in `AIToolRegistry`; Product/Order/Customer/Cart tool source files remain empty scaffolds and are not exposed in chat. A trusted store resolver is not implemented, so storefront requests currently have `store: null`.
- The backend currently has no shared API rate-limiting implementation. The public AI endpoint must be protected by an IP/session-aware distributed rate limit and usage budget before production exposure; do not assume the open route is abuse-protected.

## AI tool authorization and permissions
- `backend/src/modules/ai/security/ai-authorization.service.ts` enforces actor audience, optional channel allow-list, trusted store context requirement, and explicit confirmation for write tools when policy requires it.
- Guest actors may execute only public tools. Customer actors may execute public/customer tools. Staff actors may execute public/staff tools.
- Public write tools are denied by policy. Staff tools must declare at least one required Prisma `Permission`; missing declarations fail closed.
- `AIToolPermissionService` resolves staff permissions from the existing `RolePermission` table using the same role/permission source as the HTTP `PermissionsGuard`. `SUPER_ADMIN` bypasses the role-permission lookup, matching existing backend behavior.
- `AIAuthorizationService.assertCustomerOwnsResource` provides a final owner-ID equality assertion. Tool services must still query customer resources with the authenticated `customerId` in the database WHERE clause; do not fetch arbitrary resources and rely only on a later comparison.
- Confirmation is supplied as a separate trusted authorization option by the application confirmation flow; never accept it from model-generated tool arguments or arbitrary client body fields.
- Both security services are registered and exported by `AIModule`. Unit tests cover actor matrix, staff permission checks, super-admin behavior, confirmation, store context, channel restrictions, and customer ownership.

## Static AI knowledge policy
- Knowledge policy is a code-owned feature under `backend/src/modules/ai/knowledge/`; it is not stored in Prisma and has no Admin CRUD surface.
- `config/ai-knowledge.config.ts` defines per-actor policy for guests, customers, and each staff role. `AIKnowledgeStrategy` selects a policy using only the trusted `AIRequestContext`; `AIKnowledgeResolverService` produces the effective policy and model-facing boundary instruction.
- `AIKnowledgeModule` is imported by `AIModule`. Chat streaming and staff generate-text/generate-object inference append the resolved boundary instruction to the system prompt.
- Current defaults: guests are public-only; customers are store-scoped with general knowledge disabled; employees are store-scoped with general knowledge disabled; managers/admins are store-scoped with general knowledge enabled; super admins use global scope with general knowledge enabled. External search is disabled for every role because no external-search tool is registered.
- The current backend has no Store model/tenant relation or trusted store resolver. Store-scoped policies therefore detect missing trusted store context and instruct the model not to claim access to store-specific information; they do not provide store-specific retrieval yet.
- These model instructions are guidance, not a security boundary. Private data must continue to be protected by server-side tool authorization, permission checks, ownership checks, and properly scoped database queries. Do not treat prompt text as a substitute for access control.

## Conversation history and memory (planned; not implemented)
- AI SDK `streamText()` processes the `messages` supplied by the application; it does not persist conversations, fetch prior turns, or automatically remember previous requests.
- Future implementation: add a shared `ConversationModule`/application service used by Admin, Customer, and Public AI controllers. Persist conversations and ordered messages; load the authorized conversation history before each model call; save user, assistant, and tool-call/result messages correctly.
- Every request should include a `conversationId` plus the new message, not trust a client-supplied full history as canonical. Backend must validate actor ownership and scope (staff/user, customer ID, or guest session) before loading or appending messages.
- Keep the existing trusted `AIRequestContext` as the authorization boundary. Conversation history is model context, never a source of trusted identity, permissions, store scope, or confirmation.
- Add bounded history selection and token-aware summarization/compaction for long conversations, preserving recent turns and important facts. Define retention/deletion policy and guest-session lifecycle before production rollout.
- This is a deferred follow-up: do not implement until explicitly requested.

## Infrastructure and credentials
- Provider-specific SDK adapters and provider configuration live under `backend/src/infrastructure/ai/providers/<provider>/`.
- `AIConfigurationService` resolves the active provider/model and returns only non-secret metadata.
- `AICredentialService` reads credentials from backend environment configuration and never exposes them through metadata.
- Operational adapters: OpenAI (`@ai-sdk/openai`), Google Gemini (`@ai-sdk/google`), Anthropic (`@ai-sdk/anthropic`), and Meta Model API / Muse (`@ai-sdk/openai` configured with Meta's OpenAI-compatible Chat Completions base URL).
- Meta's provider adapter is `infrastructure/ai/providers/meta/meta.provider.ts`; its API base URL is `https://api.meta.ai/v1`.

## Environment configuration
- Active provider: `AI_DEFAULT_PROVIDER` (default `openai`; allowed values: `openai`, `google`, `anthropic`, `meta`).
- OpenAI: `OPENAI_API_KEY`, `AI_OPENAI_MODEL`.
- Google: `GOOGLE_GENERATIVE_AI_API_KEY`, `AI_GOOGLE_MODEL`.
- Anthropic: `ANTHROPIC_API_KEY`, `AI_ANTHROPIC_MODEL`.
- Meta Model API: `MODEL_API_KEY`, `AI_META_MODEL` (default `muse-spark-1.3`).
- Credentials remain backend environment secrets; they are never persisted in the database or returned to Admin. Provider model IDs are persisted in `AISettings`.

## AI SDK compatibility
- Backend uses `ai@7.0.184`, `@ai-sdk/openai@4.0.125`, `@ai-sdk/google@4.0.128`, and `@ai-sdk/anthropic@4.0.111`.
- Google provider factory is `createGoogle` in AI SDK v7; `createGoogleGenerativeAI` is the legacy name.
- Meta Model API supports OpenAI-compatible Chat Completions; the adapter deliberately uses `createOpenAI({ baseURL }).chat(modelId)` to target that surface.
- Provider adapters return the SDK `LanguageModel` type. Application services use `generateText`, `streamText`, and structured output APIs.
- Verify installed package declarations for the exact pinned/resolved AI SDK version before relying on new SDK APIs.

## Settings persistence
- Admin AI settings expose OpenAI, Google Gemini, Anthropic, and Meta (Muse) as provider choices and allow a model ID for each.
- `AISettings` stores the selected provider and each provider's model ID. The migration `20261201090000_add_ai_settings` creates the table with the Meta model field; it must be applied to a database before deploying this schema.
- Selecting a provider without its backend API key is rejected. No automatic provider fallback is performed.

## Store public-information AI tool
- `backend/src/modules/ai/tools/store/store-tool.service.ts` composes existing `GetSettingsService` and `ShippingSettingsService`; it does not query Prisma directly.
- The service exposes a curated public projection: company name/contact/address, logo, currency/timezone, free-shipping threshold, and active shipping zones/rates. It omits internal settings IDs, favicon, timestamps, and inactive shipping zones.
- `StoreTools.getTools(context)` returns a native AI SDK `ToolSet` with `get_store_information` created by `tool()` and a strict empty Zod `inputSchema`.
- The trusted `AIRequestContext` is captured in the tool factory closure and is never accepted from model arguments. `AIAuthorizationService.assertCanExecute` runs before the existing settings services are called.
- The Store tool is registered with `AIToolRegistry`, materialized by `AIToolFactory`, and passed into the chat `streamText` call by `StreamChatService`; it is available to chat requests subject to actor/context authorization.
- `SettingsModule` exports the existing settings and shipping read services; `AIModule` imports SettingsModule and registers/exports StoreToolService and StoreTools.

## Admin assistant UI integration
- The Admin global assistant is part of the authenticated dashboard shell, not a standalone chat route.
- The header's right-side AI Assistant button toggles a right-hand shadcn/ui `Sidebar`, not a custom drawer, overlay, or resizable-panel layout. `AppShell` composes two isolated shadcn `SidebarProvider` instances: the existing navigation sidebar retains its own state, while the assistant sidebar uses the `AssistantProvider` state and is rendered on the right. The main dashboard remains in the flexible content area and yields the sidebar width when the assistant opens. The assistant sidebar uses shadcn's native off-canvas behavior on desktop and Sheet behavior on mobile.
- Chat presentation uses shadcn/ui `Message`, `Bubble`, and `MessageScroller` components; the composer uses `InputGroup` and `InputGroupTextarea`.
- Admin uses AI SDK UI `useChat` from `@ai-sdk/react` with `TextStreamChatTransport` from `ai`. This is intentionally matched to the current backend's plain-text response generated by `pipeTextStreamToResponse({ stream: result.textStream })`; do not use the default UI-message stream transport unless the backend endpoint is migrated to the UI-message stream protocol.
- The transport maps AI SDK UI message text parts into the backend `ChatRequestDto` shape (`messages: [{ role, content }]`), sends at most the latest 50 non-empty user/assistant messages, and includes the current Admin route as non-authoritative UI context in `system`. Authentication uses the existing staff session cookie with `credentials: "include"`; identity/permissions remain server-derived by `UserJwtAuthGuard`.
- `features/ai-assistant/providers/assistant-provider.tsx` owns assistant open/close state and the `useAssistantChat` instance, and exposes them through `AssistantContext`. `features/ai-assistant/hooks/use-assistant.ts` is the guarded consumer hook. `features/ai-assistant/hooks/use-assistant-chat.ts` owns chat transport. `features/ai-assistant/components/assistant.tsx` renders the shadcn `Sidebar` with `side="right"` and consumes the assistant provider context; it does not introduce a custom layout or resizable panel. `AppShell` composes the assistant provider, an assistant-specific `SidebarProvider`, the existing navigation `SidebarProvider`/`AppSidebar`, and the dashboard content. The assistant provider remains mounted while the sidebar is closed, so reopening retains the current in-memory thread; reload persistence and canonical backend conversation history remain deferred as described above.
- Plain-text stream transport does not expose structured tool-call, tool-result, usage, or finish-reason parts in the client UI. Server-side tools still execute in the backend; the UI displays the resulting assistant text. Consider migrating to `toUIMessageStreamResponse` / `pipeUIMessageStreamToResponse` if the UI later needs rich tool cards or explicit approval interactions.
- Admin files: `admin/src/components/layout/app-shell.tsx` and `app-header.tsx`; the feature is organized under `admin/src/features/ai-assistant/` with providers, hooks, focused panel components, and `api/assistant.api.ts`. Added shadcn registry components under `admin/src/components/ui/`: `message.tsx`, `bubble.tsx`, and `message-scroller.tsx`.

## Verification
- On 2026-12-01 after adding customer and public storefront chat controllers: AI module tests passed (46 tests across 12 files), backend `tsc --noEmit` passed, Nest build passed, ESLint for `src/modules/ai` passed, Prettier check for `src/modules/ai` passed, and `git diff --check` passed.
- On 2026-12-01 after the native Store tool conversion: AI module tests passed (34 tests across 7 files), backend `tsc --noEmit` passed, Nest build passed, ESLint for `src/modules/ai` passed, Prettier check for changed tool/contract files passed, and `git diff --check` passed.
- On 2026-12-01 after Registry/Factory implementation: AI module tests passed (41 tests across 9 files), backend `tsc --noEmit` passed, Nest build passed, ESLint for `src/modules/ai` passed, Prettier check for Registry/Factory/module files passed, and `git diff --check` passed.
- On 2026-12-01 after StreamChat integration: AI module tests passed (43 tests across 10 files), backend `tsc --noEmit` passed, and Nest build passed. ESLint/Prettier and diff checks were rerun after formatting; see current task history for final results.
- On 2026-12-01 after the static knowledge-policy implementation: AI module tests passed (56 tests across 16 files), backend `tsc --noEmit` passed, Nest build passed, ESLint for `src/modules/ai` passed, and backend `git diff --check` passed.
- Do not apply migrations without explicit user approval. Do not commit or push unless explicitly requested.
