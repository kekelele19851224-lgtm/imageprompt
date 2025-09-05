# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Saasfly is an enterprise-grade Next.js SaaS boilerplate built with a modern monorepo architecture using Turbo. It provides a complete solution for building SaaS applications with authentication, payments, internationalization, and enterprise features.

## Development Commands

### Core Development
- `bun install` - Install all dependencies
- `bun run dev:web` - Start development server for web app (excludes Stripe webhook)
- `bun run dev` - Start all services in development mode (parallel)
- `bun run build` - Build all packages and apps
- `bun run start` - Start production build

### Database Operations
- `bun db:push` - Push database schema changes (run from packages/db/ directory)

### Code Quality
- `bun run lint` - Run ESLint across all packages
- `bun run lint:fix` - Fix ESLint issues automatically
- `bun run typecheck` - Run TypeScript type checking across all packages
- `bun run format` - Check code formatting with Prettier
- `bun run format:fix` - Fix code formatting issues

### Utility Commands
- `bun run clean` - Clean all node_modules
- `bun run clean:workspaces` - Clean build outputs from all workspaces
- `bun run gen` - Generate new packages using Turbo generators

## Architecture Overview

### Monorepo Structure
This is a Turbo monorepo with the following structure:
- `apps/` - Applications (NextJS web app, auth-proxy)
- `packages/` - Shared packages (API, DB, UI, Auth, Stripe, Common)
- `tooling/` - Development tooling (ESLint, Prettier, Tailwind, TypeScript configs)

### Key Packages
- **api**: tRPC API layer with routers for auth, customers, health checks, k8s, and Stripe
- **db**: Database layer using Prisma with PostgreSQL and Kysely for type-safe queries
- **auth**: Authentication using Clerk (primary) with NextAuth as alternative
- **ui**: Shared UI components built with Radix UI and Tailwind CSS
- **stripe**: Payment processing and subscription management
- **common**: Shared utilities, configurations, and email templates

### Technology Stack
- **Framework**: Next.js 14 with App Router
- **Database**: PostgreSQL with Prisma + Kysely
- **Authentication**: Clerk (primary), NextAuth.js (alternative)
- **Payments**: Stripe
- **UI**: Tailwind CSS, Shadcn/ui, Radix UI, Framer Motion
- **State Management**: Zustand, React Query
- **Type Safety**: TypeScript, Zod
- **Package Manager**: Bun
- **Monorepo**: Turborepo

### API Architecture
- Uses tRPC for end-to-end type safety
- Server-side rendering optimized with custom RSC (React Server Components) links
- API routes handle authentication, customers, health checks, Kubernetes operations, and Stripe webhooks
- Authentication context passed through tRPC procedures

### Database Architecture
- PostgreSQL with Prisma schema
- Key models: Customer, Account, User, Session
- Subscription plans: FREE, PRO, BUSINESS
- Stripe integration for payment processing

### Internationalization
- Built-in i18n support with multiple languages (en, ja, ko, zh)
- Dictionary-based translations stored in `apps/nextjs/src/config/dictionaries/`

### Content Management
- Uses Contentlayer2 for MDX-based content (blog posts, documentation)
- Content stored in `apps/nextjs/src/content/` with support for authors, blogs, docs, and guides

## Development Workflow

### Environment Setup
1. Copy `.env.example` to `.env.local` and configure environment variables
2. Set up PostgreSQL database (local or Vercel Postgres)
3. Run `bun db:push` to initialize database schema
4. Start development with `bun run dev:web`

### Adding New Features
- Follow existing patterns in the codebase
- Use workspace packages for shared functionality
- Ensure type safety with TypeScript and Zod schemas
- Add tests where applicable
- Run linting and type checking before committing

### Authentication
- Primary authentication provider is Clerk
- Alternative NextAuth.js implementation available on feature-nextauth branch
- User context available through tRPC procedures and Next.js middleware

### Styling
- Uses Tailwind CSS with custom configuration
- UI components built with Shadcn/ui and Radix UI
- Custom animations with Framer Motion
- Responsive design patterns throughout

### Admin Features
- Admin dashboard available at `/admin/dashboard`
- Configure admin emails via `ADMIN_EMAIL` environment variable
- Access restricted based on email addresses

This codebase prioritizes type safety, developer experience, and enterprise-grade features while maintaining clean architecture patterns.