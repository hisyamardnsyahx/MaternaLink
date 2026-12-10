# Contributing to MaternaLink

Thank you for contributing to MaternaLink. This guide outlines the development workflow, coding conventions, and pull request requirements.

## Prerequisites

- Node.js `>= 20` (recommended: `22`)
- pnpm `10.11.0`
- Docker Desktop (for local PostgreSQL and optional full-stack containers)
- Python `3.12` (only if modifying `services/speech-stt`)

## Local Setup

1. Clone the repository and install dependencies:

   ```bash
   pnpm install
   ```

2. Copy environment templates:

   ```bash
   cp .env.example .env
   cp apps/api/.env.example apps/api/.env
   cp apps/web/.env.example apps/web/.env
   ```

3. Start PostgreSQL, run migrations, and seed demo data:

   ```bash
   docker compose up -d postgres
   pnpm run prisma:generate
   pnpm run prisma:deploy
   pnpm run prisma:seed
   ```

4. Start the development servers:

   ```bash
   pnpm run dev
   ```

## Branching & Commit Convention

- Branch from `main` using descriptive names (`feat/...`, `fix/...`, `refactor/...`, `docs/...`, `chore/...`).
- Follow [Conventional Commits](https://www.conventionalcommits.org/):
  - `feat:` new feature
  - `fix:` bug fix
  - `refactor:` code restructuring without behavior change
  - `docs:` documentation updates
  - `chore:` tooling, config, or dependency maintenance

## Pull Request Checklist

Before opening a pull request:

1. Ensure `pnpm run build` passes without errors.
2. Run `pnpm run test:e2e` if your changes touch `apps/api` or Prisma schema/migrations.
3. Never commit `.env` files, credentials, or local build/test outputs.
4. Update `README.md` or `.env.example` files when adding new environment variables, routes, or endpoints.
