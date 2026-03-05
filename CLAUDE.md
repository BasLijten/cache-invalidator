# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```sh
npm install       # Install dependencies
npm run dev       # Start development server (Next.js)
npm run build     # Build for production
npm run start     # Start production server
```

There is no lint script in package.json; ESLint can be run via `npx eslint .`.

There is no test suite — full end-to-end testing requires running within the Sitecore Marketplace context or mocking the SDK.

## Architecture

This is a **Sitecore Marketplace Extension Starter** built with Next.js 15 (App Router), React 19, and Tailwind CSS v4. The app runs inside an iframe embedded in Sitecore XM Cloud, communicating with the host via the `@sitecore-marketplace-sdk/client` SDK.

### Extension Points

Each extension is a distinct Next.js route under `src/app/`:

- `src/app/dashboard-widget-extension/page.tsx` — Dashboard widget in XM Cloud
- `src/app/pages-contextpanel-extension/page.tsx` — Context panel in the Pages editor

To add a new extension: create `src/app/<extension-name>/page.tsx`.

Extension routes **cannot** be accessed directly in the browser; they must be invoked from within the Sitecore XM Cloud environment.

### Marketplace SDK Pattern

All extension pages must be Client Components (`"use client"`). Use the `useMarketplaceClient` hook at `src/utils/hooks/useMarketplaceClient.ts`:

```tsx
"use client";
import { useMarketplaceClient } from "@/src/utils/hooks/useMarketplaceClient";

export default function MyExtension() {
  const { client, isInitialized, error } = useMarketplaceClient();
  // ...
}
```

The hook initializes a singleton `ClientSDK` targeting `window.parent` (iframe parent) with the `XMC` module. It handles retries (default 3 attempts, 1s delay).

SDK interaction patterns:
- `client.query("application.context")` — get app metadata
- `client.query("pages.context", { subscribe: true, onSuccess: cb })` — subscribe to page changes in Pages editor
- `client.execute("command.name", params)` — send commands
- `client.setValue(value)` — update a custom field value

### Path Aliases

`@/*` maps to the repo root (e.g., `@/src/...`, `@/components/...`).

### UI Components

Shadcn/ui components live in `components/ui/` (repo root). Additional chart components are at `src/components/ui/chart.tsx`.

### Iframe Constraints

- Authentication is provided by the parent Sitecore context via the SDK.
- Avoid navigation that breaks out of the iframe; use SDK navigation methods instead.
- Design UIs to fit small iframe contexts (dashboard widgets, panels).
