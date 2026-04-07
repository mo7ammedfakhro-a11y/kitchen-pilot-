# Kitchen Pilot

A management suite for home-based food businesses featuring inventory tracking, recipe costing, and sales analytics. Built with Vite + React 19 + TypeScript.

## Cursor Cloud specific instructions

### Tech stack

- **Frontend**: Vite 6, React 19, TypeScript 5.8, React Router DOM v6
- **Package manager**: npm (uses `package-lock.json`)
- **External services** (not required for dev server): Firebase or Supabase for auth/data, Polar for payments

### Running the dev server

```bash
npm run dev
```

Starts Vite on `http://localhost:5173/` with HMR. Use `--host 0.0.0.0` to expose on all interfaces.

### Build

```bash
npm run build
```

Outputs to `dist/`. Also serves as the TypeScript type-check since `tsc` is not configured as a separate script.

### Notes

- There is no dedicated lint script in `package.json`. TypeScript checking happens implicitly via `vite build`.
- There are no automated tests configured yet (no test runner or test files).
- The `main` branch contains only a README. The application scaffold lives on branch `cursor/kitchen-pilot-scaffold-4d68` — make sure your working branch includes those files.
- Firebase/Supabase setup docs exist at `FIREBASE_SETUP.md` and `SUPABASE_SETUP.md` but the referenced service files (`/services/firebase.ts`, `/services/supabase.ts`) do not yet exist.
