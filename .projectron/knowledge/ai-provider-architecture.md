# AI provider architecture foundation

Updated: 2026-12-01

## Application contracts and strategy resolution
- Application-owned contracts: `backend/src/modules/ai/contracts/ai-provider.interface.ts` and `ai-provider.tokens.ts`.
- `AIProviderRegistry` injects the `AI_PROVIDER_ADAPTERS` collection, indexes adapters by provider ID, rejects duplicate registrations at construction, and provides strict `get`/`getAll` lookup.
- `AIProviderFactory.resolveActiveModel()` asks `AIConfigurationService` for the configured provider/model, resolves that exact adapter from the registry, and returns `{ providerId, modelId, model }`. It never silently falls back to another provider.
- Factory/registry unit tests cover provider lookup/listing, missing adapters, duplicate registration, configured model resolution and no-fallback behavior (6 tests).

## Infrastructure and credentials
- Provider-specific SDK adapters and provider configuration live under `backend/src/infrastructure/ai/providers/<provider>/`.
- `AIConfigurationService` resolves the active provider/model and returns only non-secret metadata.
- `AICredentialService` reads credentials from backend environment configuration and never exposes them through metadata.
- Adapters: OpenAI (`@ai-sdk/openai`), Google Gemini (`@ai-sdk/google`), and Anthropic (`@ai-sdk/anthropic`). Provider SDK construction stays in infrastructure.

## Environment configuration
- Active provider: `AI_DEFAULT_PROVIDER` (default `openai`; allowed values: `openai`, `google`, `anthropic`).
- OpenAI: `OPENAI_API_KEY`, `AI_OPENAI_MODEL`.
- Google: `GOOGLE_GENERATIVE_AI_API_KEY`, `AI_GOOGLE_MODEL`.
- Anthropic: `ANTHROPIC_API_KEY`, `AI_ANTHROPIC_MODEL`.
- Model IDs are explicit configuration; adapters do not auto-discover models or credentials.

## AI SDK compatibility
- Backend uses `ai@7.0.184`, `@ai-sdk/openai@4.0.125`, `@ai-sdk/google@4.0.128`, and `@ai-sdk/anthropic@4.0.111`.
- Google provider factory is `createGoogle` in AI SDK v7; `createGoogleGenerativeAI` is the legacy name.
- Provider adapters return the SDK `LanguageModel` type. Application services will call `generateText`, `streamText`, and structured output APIs.

## Pending integration
- `ai.module.ts` is still empty: provider adapter array token binding, registry/factory providers, infrastructure module imports and exports are not wired yet.
- AI environment validation and `.env.example` entries are pending.
- Controller, request/response DTOs, generation/chat services and endpoint tests are pending.
- No Admin-managed credential persistence or encryption exists yet; only backend environment variables are supported.

## Verification (2026-12-01)
- `pnpm exec tsc --noEmit`: PASS.
- `pnpm exec vitest run src/modules/ai/strategies/ai-provider.factory.spec.ts`: PASS (6 tests).
- ESLint for the three strategy files: PASS.
- `pnpm build`: PASS.
- `git diff --check`: PASS.
- Earlier package install reported `ERR_PNPM_IGNORED_BUILDS` for optional `msgpackr-extract`; install policy was not changed and build scripts were not approved.
