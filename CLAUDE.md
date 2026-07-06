# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Project

Arcade Vault — a platform for playing games online and competing for points (per README.md, written in Spanish). The codebase is currently a fresh, unmodified `create-next-app` scaffold (App Router, TypeScript, Tailwind CSS v4) — no game/vault features have been implemented yet.

## Critical: this is not standard Next.js

`package.json` pins `next@16.2.10`, a version with breaking changes vs. the Next.js you were trained on. **Before writing any Next.js code** (routing, config, data fetching, server/client components, etc.), read the relevant page under `node_modules/next/dist/docs/` — it is organized into `01-app`, `02-pages`, `03-architecture`, `04-community`. Do not assume APIs or conventions from training data; verify against these docs first.

## Commands

- `npm run dev` — start the dev server
- `npm run build` — production build
- `npm run start` — run the production build
- `npm run lint` — ESLint (flat config in `eslint.config.mjs`, extends `eslint-config-next` core-web-vitals + typescript rules)

There is no test setup in this repo yet (no test runner configured).

## Architecture

- App Router only, under `app/`. `app/layout.tsx` defines the root HTML shell and loads the Geist Sans/Mono fonts via `next/font/google`. `app/page.tsx` is the current homepage (still the default create-next-app boilerplate).
- Styling is Tailwind CSS v4 via `@tailwindcss/postcss`, configured through `@import "tailwindcss"` in `app/globals.css` (no separate `tailwind.config`). Theme tokens (`--background`, `--foreground`, fonts) are defined with CSS variables and Tailwind's `@theme inline`, with a `prefers-color-scheme: dark` override.
- Path alias `@/*` maps to the repo root (see `tsconfig.json`).
- Static assets live in `public/`.

## Spec-driven workflow

README.md notes this project follows a spec-driven design workflow using `/spec` and `/spec-impl` commands, based on the skills from `Klerith/fernando-skills` (installed via `npx skills@latest add Klerith/fernando-skills`). These skills are not currently installed in this repo — if asked to add a feature, check whether the user expects you to install/use that skill set first rather than implementing ad hoc.


##Hola Mundo