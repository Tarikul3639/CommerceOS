# Admin AI Assistant Markdown Rendering

## Implementation
- AI Assistant message text is rendered through the reusable `admin/src/features/ai-assistant/components/markdown-renderer.tsx` component.
- Parsing uses `react-markdown` with `remark-gfm`; raw HTML is not enabled.
- Supported formatting includes headings, paragraphs, emphasis, ordered/unordered and task lists, links, blockquotes, inline/fenced code, tables, and GitHub Flavored Markdown strikethrough/autolinks.
- Tables are wrapped in a horizontally scrollable container. External links open in a new tab with `noopener noreferrer`; Markdown images are lazy-loaded and use `no-referrer`.
- Styling reuses the existing `rich-text-content` rules in `admin/src/styles/rich-text.css`, with AI Assistant-specific refinements in `admin/src/styles/ai-assistant.css` (imported from `admin/src/app/globals.css`). No separate Typography plugin or shadcn Markdown component is required.

## Verification
- Admin `pnpm typecheck`: passed.
- Admin `pnpm lint`: passed.
- Admin `pnpm build`: passed.
- Prettier check and `git diff --check`: passed.
