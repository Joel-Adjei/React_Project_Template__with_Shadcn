# React + TypeScript + Vite + shadcn/ui — Template

<img src="/vite.svg" alt="Vite" width="96" />

A lightweight starter template using Vite + React + TypeScript with Tailwind CSS and shadcn/ui components (Radix + lucide icon library). Includes example components, a small UI system, and helpful dev tooling (ESLint, TypeScript configuration, Vite aliases).

Table of contents
- Quick Start
- Scripts
- Project structure
- Styling & themes
- Aliases & TypeScript paths
- Using the included components (examples)
- Adding shadcn components
- Troubleshooting & tips

---

## Quick Start

Requirements
- Node.js 18+ (LTS recommended)
- npm (bundled with Node) — you can also use pnpm/yarn, but commands below use npm.

Install dependencies
```bash
npm install
```

Run the dev server
```bash
npm run dev
# open http://localhost:5173
```

Build for production
```bash
npm run build
```

Preview the production build locally
```bash
npm run preview
```

Lint the project
```bash
npm run lint
```

---

## Scripts

- `npm run dev` — starts Vite dev server.
- `npm run build` — runs `tsc -b` (TypeScript build) then `vite build`.
- `npm run preview` — serves a local preview of the production build.
- `npm run lint` — runs ESLint over the codebase.

---

## Project structure (important files)

- index.html — Vite entry HTML.
- vite.config.ts — Vite config with plugin setup and path alias ("@" => ./src).
- components.json — shadcn/ui configuration for component generation and Tailwind settings.
- tsconfig.json / tsconfig.app.json — TypeScript project references and path aliases.
- src/
  - main.tsx — app bootstrap.
  - App.tsx — top-level application component (renders the example).
  - index.css — global styles, Tailwind imports, theme variables.
  - lib/utils.ts — small helper: `cn(...)` (clsx + tailwind-merge).
  - components/ — example components and shadcn/ui components:
    - components/example.tsx — layout/example helpers.
    - components/component-example.tsx — an app page showing many UI components.
    - components/ui/* — individual UI primitives (Button, Input, AlertDialog, etc.)

This repo uses TypeScript project references and keeps UI components in `src/components/ui` so they can be consumed via path aliases.

---

## Styling & UI system

- Tailwind CSS is set up and integrated via `@tailwindcss/vite` plugin and `src/index.css`.
- The project imports:
  - `@fontsource-variable/inter` for Inter variable font.
  - `shadcn/tailwind.css` (the shadcn Tailwind reset/utility layer).
  - `tw-animate-css` for utility animations.
- The theme variables (colors, radius, etc.) are declared in `src/index.css` — edit that file to customize global design tokens (colors, radius, shadow, etc).

Tip: After changing Tailwind config or css variables, restart the dev server for Vite to pick up some config changes.

---

## Aliases & TypeScript paths

Vite alias is configured in `vite.config.ts`:
```ts
resolve: {
  alias: {
    "@": path.resolve(__dirname, "./src"),
  },
},
```

TypeScript paths are declared in `tsconfig.json`:
```json
"paths": {
  "@/*": ["./src/*"]
}
```

This allows imports like:
```ts
import { Button } from "@/components/ui/button"
```

Editor tip: Most editors (VS Code) will pick up the tsconfig paths. If auto-imports or path resolution doesn't work, reload the window / restart the TS server.

---

## Using the included components (examples)

There is a ready example component shown at the app root. Try copying these snippets into your code to test:

- Using the exported Button and Input components:
```tsx
import React from "react"
import { Button } from "@/components/ui/button"
import { Input } from "@/components/ui/input"

export function Demo() {
  return (
    <div className="p-6">
      <Input placeholder="Type here…" />
      <div className="mt-4">
        <Button onClick={() => alert("Clicked!")}>Click me</Button>
      </div>
    </div>
  )
}
```

- Using the AlertDialog (Radix-based):
```tsx
import React from "react"
import {
  AlertDialog,
  AlertDialogTrigger,
  AlertDialogContent,
  AlertDialogHeader,
  AlertDialogTitle,
  AlertDialogDescription,
  AlertDialogFooter,
  AlertDialogAction,
  AlertDialogCancel
} from "@/components/ui/alert-dialog"
import { Button } from "@/components/ui/button"

export function ConfirmDemo() {
  return (
    <AlertDialog>
      <AlertDialogTrigger asChild>
        <Button>Open dialog</Button>
      </AlertDialogTrigger>
      <AlertDialogContent>
        <AlertDialogHeader>
          <AlertDialogTitle>Confirm action</AlertDialogTitle>
          <AlertDialogDescription>
            Are you sure you want to proceed?
          </AlertDialogDescription>
        </AlertDialogHeader>
        <AlertDialogFooter>
          <AlertDialogCancel>Cancel</AlertDialogCancel>
          <AlertDialogAction variant="destructive">Confirm</AlertDialogAction>
        </AlertDialogFooter>
      </AlertDialogContent>
    </AlertDialog>
  )
}
```

- The app root (App.tsx) currently renders:
```ts
import { ComponentExample } from "@/components/component-example";
export function App() {
  return <ComponentExample />
}
```
Open the app to see a comprehensive demo of many included components.

---

## Adding / regenerating shadcn components

This template includes a `components.json` file (shadcn configuration). If you use the shadcn CLI or generate additional components, keep these steps in mind:
1. Update `components.json` as needed (aliases, style).
2. Generate components with the shadcn tooling (if you use it locally).
3. Add the generated files under `src/components/ui` or follow your chosen file structure.
4. Restart the Vite dev server if you add new Tailwind classes or change Tailwind config.

Note: This repo already ships many shadcn-style UI components — use them as a reference for building new components.

---

## Troubleshooting & tips

- Dev server not reloading after CSS changes:
  - Restart the dev server. Tailwind and Vite sometimes require a restart for config changes.
- TypeScript path resolution issues:
  - Reload your editor window or restart the TypeScript server.
- Tailwind classes not applied:
  - Ensure classes are present in the scanned files or added to safelist if generated dynamically.
- Linting:
  - Run `npm run lint`. ESLint config is in `eslint.config.js` and targets .ts/.tsx files.

Recommended next steps
- Replace the demo page with your app layout in `src/App.tsx`.
- Update `src/index.css` tokens to match your design system.
- Add environment variables (via `.env`) as needed for API URLs, etc.
- Commit a LICENSE file if you plan to open source this template.

---

If you'd like, I can:
- Add a small CONTRIBUTING.md with development guidelines.
- Add a recommended VS Code workspace settings file that configures prettier/eslint and path alias assistance.
- Add a short script or README section showing how to scaffold a new component from a template.

Happy building!