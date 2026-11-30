# Banner image and video media support

Updated: 2026-11-30

## Verified implementation

Banner media supports two persisted media types:
- `IMAGE`: responsive desktop image plus optional mobile image, retaining the existing Cloudinary image workflow.
- `VIDEO`: either a YouTube URL or a directly uploaded MP4/WebM video stored in Cloudinary.

### Backend
- Prisma model: `backend/prisma/models/banner.prisma`.
- `BannerMediaType` enum: `IMAGE`, `VIDEO`.
- Added nullable `videoUrl` and `videoPublicId`.
- Existing image URL/public ID fields are nullable so video banners do not require placeholder images.
- Create/update DTOs and services validate media-type-specific fields. Legacy create clients that omit `mediaType` default to `IMAGE`.
- Public storefront feed returns `mediaType`, image URLs, and video URL.
- Delete/replacement cleanup uses Cloudinary resource type `video` for uploaded video public IDs and `image` for image IDs.
- Migration `20261130120000_add_banner_video_media` was applied to local PostgreSQL database `commerceos`; Prisma migrate status confirmed schema up to date.

### Admin
- Banner create/update form includes a media type selector.
- Image mode retains desktop/mobile upload.
- Video mode accepts YouTube URL or direct video URL, or uploads MP4/WebM to Cloudinary (100 MB client-side limit).
- Detail preview supports YouTube iframe and direct HTML video.
- Banner list identifies video rows with a video icon instead of an empty image thumbnail.

### Storefront
- Banner slide renders image, YouTube iframe, or direct HTML video.
- YouTube parser supports watch, youtu.be, Shorts, live, and embed URL formats.
- YouTube embed uses youtube-nocookie.com with muted autoplay/loop parameters.
- Direct videos use muted autoplay, loop, playsInline and controls.
- Existing image banner responsive desktop/mobile rendering is preserved.

## Verification performed
- Prisma format, validate, generate, and migrate deploy: passed.
- Prisma migrate status: database up to date.
- Backend TypeScript check, ESLint for changed backend banner/cloudinary files, Nest build: passed.
- Admin typecheck, ESLint for banner feature and upload hook, production build: passed.
- Storefront typecheck, ESLint for banner feature, production build: passed.
- Git diff --check passed for backend, Admin, and Storefront.
- No commit or push was made for this feature.
- Runtime browser playback against actual YouTube/Cloudinary media was not tested.

## Constraints
- Keep image banners backward compatible.
- Keep Cloudinary SDK/resource-specific deletion inside backend infrastructure.
- Do not require a placeholder image for video banners.
- Direct video upload currently accepts MP4 and WebM only; MOV is intentionally excluded for predictable browser playback.
