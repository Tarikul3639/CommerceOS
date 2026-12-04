# CommerceOS

**CommerceOS** is an ecommerce platform with a customer storefront, staff operations dashboard and centralized NestJS API.

![CommerceOS Storefront](docs/screenshots/storefront/homepage.png)

## Applications

| App | Purpose | Stack |
|---|---|---|
| [Storefront](storefront/README.md) | Customer shopping experience | Next.js 16, React 19, TypeScript |
| [Admin](admin/README.md) | Store operations and management | Next.js 16, React 19, TypeScript |
| [Backend](backend/README.md) | API, business rules and integrations | NestJS 11, Prisma 7, PostgreSQL |

## Key capabilities

- **Commerce:** products, categories, brands, variants, cart, checkout, orders and returns
- **Operations:** inventory, stock reservations, purchasing, suppliers and customer management
- **Payments:** checkout orchestration, Stripe hosted checkout, payment records and refund workflow
- **Engagement:** wishlist, discounts, banners, announcements, notifications and messaging
- **Administration:** analytics, staff/users, role-based permissions, activity logs and settings
- **Platform:** AI assistant, Cloudinary media, PDF documents, email and background jobs

## Technology

- **Backend:** NestJS 11, TypeScript, Prisma 7, PostgreSQL
- **Admin:** Next.js 16, React 19, Redux Toolkit / RTK Query, Tailwind CSS 4, shadcn/ui
- **Storefront:** Next.js 16, React 19, TanStack Query, Zustand, Tailwind CSS 4, shadcn/ui
- **Infrastructure:** Redis 7, BullMQ, Docker Compose, Cloudinary, Puppeteer
- **Payments:** provider-neutral payment layer; Stripe adapter implemented for hosted checkout

## Repository

~~~text
CommerceOS/
├── admin/          # Staff dashboard (Git submodule)
├── backend/        # NestJS API, Prisma schema, migrations and seeds
├── storefront/     # Customer storefront (Git submodule)
├── docs/           # Product and engineering documentation
├── product-assets/ # Product media source assets
└── docker-compose.yml
~~~

## Run locally

Docker Compose starts PostgreSQL, Redis, backend, Admin and Storefront:

~~~bash
docker compose up --build
~~~

Default host ports: Admin 4000, Storefront 3000, API 5000, PostgreSQL 5433 and Redis 6380. Configure environment values before running; never commit secrets.

## Screenshots

| Storefront | Admin |
|---|---|
| ![Storefront products](docs/screenshots/storefront/products.png) | ![Admin dashboard](docs/screenshots/admin/dashboard.png) |
| ![Product details](docs/screenshots/storefront/product-detail.png) | ![Admin products](docs/screenshots/admin/products.png) |

## Live applications

- [Storefront](https://commerceos-storefront.vercel.app/)
- [Admin](https://commerceos-admin-beryl.vercel.app/)

## Documentation and project governance

Start with [the documentation hub](docs/README.md). The [portfolio case study](docs/portfolio.md) presents the product and selected engineering work. [Credits](docs/CREDITS.md) and [licensing status](docs/LICENSE.md) are documented separately.

For engineering work, consult [PROJECT_ARCHITECTURE.md](PROJECT_ARCHITECTURE.md), [CHECKOUT_ARCHITECTURE.md](CHECKOUT_ARCHITECTURE.md), [ROADMAP_NEXT.md](ROADMAP_NEXT.md) and [AGENTS.md](AGENTS.md).

> **Implementation status:** Not every planned capability is production complete. Stripe is the implemented hosted-checkout adapter; other gateway names must not be treated as live integrations. Purchase receiving and environment-specific migration/acceptance verification also have known constraints. See the feature catalogue and engineering roadmap before making release claims.
