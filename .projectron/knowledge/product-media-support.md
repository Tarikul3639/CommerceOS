# Product media: image and video URL support

Updated: 2026-11-30

## Product decision

Product media supports IMAGE uploads and VIDEO uploads/direct MP4-WebM URLs/public YouTube, Facebook, and TikTok URLs. Admin users paste a normal public video URL; no iframe/embed HTML input is accepted. Provider-specific player URLs are derived by presentation utilities.

## Backend

- Prisma `ProductMediaType` contains only `IMAGE` and `VIDEO`.
- Product media records keep nullable image and video URL/public ID fields with product relation and sort order.
- Migration `20261130150000_remove_iframe_product_media` rebuilt the enum and maps legacy IFRAME values to VIDEO. Before applying it, local DB was checked (13 IMAGE, 1 VIDEO, no IFRAME); verified backup at `/tmp/commerceos-before-product-media-provider-migration.dump`.
- URL policy is `src/modules/catalog/product-images/utils/product-video-url.util.ts`; accepts HTTPS MP4/WebM and recognized public YouTube/Facebook/TikTok URLs, rejects arbitrary iframe URLs and HTML.
- Product media DTOs accept only IMAGE/VIDEO. Cloudinary video deletion uses video resource type. Product listing cards remain image-only and checkout image selection excludes videos.

## Admin

- Global reusable media components are in `src/components/media/`: `media-image.tsx` (`MediaImage`, Next Image wrapper with optional shared viewer), `media-video.tsx` (`MediaVideo`, native video or provider embed renderer with optional modal preview), and `app-image.tsx` (existing avatar-style image component). Exports are in `index.ts`.
- Reusable video preview dialog is in `src/components/dialogs/video-preview-dialog.tsx` as `VideoPreviewDialog`, exported from the dialogs barrel. It accepts controlled `open`/`onOpenChange`, `src`, `title`, `embed`, `autoPlay`, `muted`, `loop`, `controls`, and `poster`; it handles direct MP4/WebM playback and provider iframe embeds. Reuse this dedicated component anywhere a video preview dialog is needed.
- Existing shared viewer lives in `src/components/image-viewer/` and is mounted by the Admin root layout. It supports full-screen image preview, wheel zoom, drag/pan, keyboard and arrow navigation, reset zoom, and thumbnail navigation.
- Product detail main gallery uses `MediaImage` and `MediaVideo` through the product-specific `product-media-player.tsx` adapter. Product Media editor tiles use `MediaImage` and `MediaVideo`; video tiles show a play action and open the reusable `VideoPreviewDialog` for direct MP4/WebM or recognized YouTube/Facebook/TikTok URLs. Existing saved videoUrl and new draft video URLs/blob previews are passed to the player.
- Product media form entry point is `src/features/products/components/form/product-media-manager.tsx`; state/upload/save/removal is `src/features/products/hooks/use-product-media.ts`; UI pieces include upload, type selector, grid, and tile.
- Product update tab label is Media; `tab=images` remains for route compatibility.

## Storefront

- Global reusable components are in `components/media/`: `media-image.tsx` (`MediaImage`, Next Image wrapper with shared viewer support), `media-video.tsx` (`MediaVideo`, native video or provider embed renderer), and `media-viewer.tsx` (`MediaViewerProvider`/`useMediaViewer`). Exports are in `index.ts`.
- `MediaViewerProvider` is mounted in `app/layout.tsx`.
- Product details gallery uses `MediaImage`; product video adapter `features/product/components/product-details/product-media-player.tsx` uses `MediaVideo`.
- Storefront image preview now matches the Admin viewer interaction model: full-screen/lightbox presentation, wheel zoom up to 8x, drag-to-pan while zoomed, reset zoom, previous/next arrows, keyboard arrow navigation, image counter, and clickable thumbnail strip. The viewer resets zoom/pan when opening or changing images.
- Keep `MediaImageViewer` mounted while changing the active image. Do not key the viewer by `visible` or `index`: changing an image must update the existing Dialog content without triggering a close/open animation cycle. Reset zoom/pan in the navigation handlers instead.
- Provider URL parsing is in `features/product/utils/product-video.utils.ts`. YouTube uses youtube-nocookie; Facebook public video/reel uses Facebook Embedded Video Player; canonical TikTok video URL uses TikTok Player; direct MP4/WebM uses native video with muted autoplay/loop/inline/controls.

## Provider limitations

- Social videos must be public and embeddable under provider privacy, age, region, and owner settings.
- TikTok requires canonical `https://www.tiktok.com/@account/video/VIDEO_ID`; short redirect links are not resolved.
- Facebook requires a public video/reel permalink.
- Social-provider autoplay is controlled by the provider; only direct MP4/WebM requests muted autoplay.

## Verification

- Earlier product media work: backend Prisma checks/migration, backend build and provider URL tests, Admin/Storefront typecheck/build and changed-file lint recorded as passed in prior task.
- Reusable media components update (2026-11-30): Admin `pnpm exec tsc --noEmit` PASS; Admin changed-file ESLint PASS; Storefront `pnpm exec tsc --noEmit` PASS; Storefront changed-file ESLint PASS; Admin and Storefront `git diff --check` PASS.
- Storefront viewer parity update (2026-11-30): Storefront `pnpm exec tsc --noEmit` PASS; `pnpm exec eslint components/media/media-viewer.tsx` PASS; `git diff --check -- storefront/components/media/media-viewer.tsx` PASS.
- Admin product-media video preview update (2026-11-30): Admin `pnpm exec tsc --noEmit` PASS; ESLint for `src/components/media/media-video.tsx` and `src/features/products/components/form/product-media-tile.tsx` PASS; `git diff --check` for both files PASS.
- Admin dedicated VideoPreviewDialog extraction (2026-11-30): Admin `pnpm exec tsc --noEmit` PASS; ESLint for `src/components/dialogs/video-preview-dialog.tsx`, `src/components/dialogs/index.ts`, and `src/components/media/media-video.tsx` PASS; repository `git diff --check` PASS.
- No browser interaction or live provider playback test performed for the latest preview update. No commit/push made.
