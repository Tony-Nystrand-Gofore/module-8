# Dependency Migration Plan

Versions checked against npm on 2026-12-29.

## Summary

Every dependency can move to its latest version except TypeScript, which should stop at 6.0.3 because `typescript-eslint` does not support TypeScript 7 yet. Do the work in five phases, one pull request each, with React last.

- **Biggest risk:** upgrading React without changing the code gives a blank page, while the build and all unit tests still pass. Phase 5 must be checked in a browser.
- **Do first:** move CI from Node 20 to Node 24. Several target versions do not support Node 20.
- **Security:** `npm audit` reports 10 vulnerabilities today (2 critical, 3 high, 5 moderate). After all phases and a final `npm audit fix`, it reports 0.

### What was tested

The upgrade was tried in a separate copy of the project, in one step rather than phase by phase:

| Check | Result |
|---|---|
| All target versions, no code changes | Build and 17 unit tests pass, but the page is blank |
| Plus `createRoot`, string refs still in place | Page is still blank |
| Plus string refs removed | All 18 e2e tests pass (production build, Microsoft Edge) |
| Install commands below, in order | Resolve without `--force` or `--legacy-peer-deps` |

Not tested: the app after each individual phase, Supabase sign-in against a real project, and visual appearance after the Bootstrap upgrade.

## Target versions

| Package | Current | Target | Phase |
|---|---|---|---|
| `tailwindcss`, `autoprefixer`, `postcss` | 3.3.6, 10.4.16, 8.5.28 | Remove (unused) | 1 |
| `@typescript-eslint/eslint-plugin`, `@typescript-eslint/parser` | 6.11.0 | Remove (replaced by `typescript-eslint`) | 1 |
| `vite` | 8.3.1 | 8.4.6 | 1 |
| `@vitejs/plugin-react` | 6.1.1 | 6.4.0 | 1 |
| `vitest`, `@vitest/coverage-v8` | 5.0.2 | 5.1.2 | 1 |
| `jsdom` | 22.1.0 | 31.3.0 | 1 |
| `@playwright/test` | 1.64.1 | 1.66.1 | 1 |
| `@testing-library/user-event` | 14.5.1 | 14.6.15 | 1 |
| `typescript` | 4.9.5 | 6.0.3 (latest is 7.1.2) | 2 |
| `typescript-eslint` | Not installed | 8.79.0 | 2 |
| `eslint` | 8.54.0 | 10.17.0 | 2 |
| `@eslint/js` | 8.50.0 | 10.0.1 | 2 |
| `eslint-plugin-react-hooks` | 4.6.0 | 7.1.1 | 2 |
| `eslint-plugin-react-refresh` | 0.4.5 | 0.5.8 | 2 |
| `globals` | 13.24.0 | 17.15.1 | 2 |
| `bootstrap` | 4.6.2 | 5.3.9 | 3 |
| `react-bootstrap` | 1.6.8 | 2.10.10 | 3 |
| `lucide-react` | 0.344.0 | 1.96.0 | 3 |
| `@supabase/supabase-js` | 1.35.4 | 2.121.0, or remove | 4 |
| `react`, `react-dom` | 17.0.2 | 19.3.1 | 5 |
| `@types/react` | 17.0.71 | 19.3.4 | 5 |
| `@types/react-dom` | 17.0.20 | 19.3.0 | 5 |
| `@testing-library/react` | 12.1.5 | 16.3.3 | 5 |
| `@testing-library/dom` | Not a direct dependency | 10.4.2 | 5 |
| `@testing-library/jest-dom` | 5.16.5 | 8.0.0 | 5 |
| `@testing-library/react-hooks` | 8.0.1 | Remove (built into `@testing-library/react`) | 5 |

## Before you start

1. **Commit the current work**, so each phase starts from a clean state.
2. **Move CI to Node 24.** In `.github/workflows/1-step.yml`, change `node-version` from `'20'` to `'24'`. Use Node 24.15 or later locally too. `vitest` 5.1, `jsdom` 31, `@supabase/supabase-js` 2.121 and `jest-dom` 8 all need Node 22 or later, and `jsdom` sets the 24.15 minimum.
3. **Run lint, type check and unit tests in CI.** Today it runs only the build and e2e tests. Add lint and type check once phase 2 has made them pass.
4. **Record a baseline:** 17 unit tests pass. Lint and type check already fail because of tool version mismatches, and phase 2 fixes that. Run the e2e tests as well; they need Google Chrome on Windows and macOS.

On Windows, run Vitest from a path with an uppercase drive letter (`C:\...`). It crashed when started from `c:\...`.

## Phase 1: Clean-up and test tools

Low risk. This phase includes the Vite security fixes.

```sh
npm uninstall tailwindcss autoprefixer postcss @typescript-eslint/eslint-plugin @typescript-eslint/parser
npm i -D -E vite@8.4.6 @vitejs/plugin-react@6.4.0 vitest@5.1.2 @vitest/coverage-v8@5.1.2 jsdom@31.3.0 @playwright/test@1.66.1 @testing-library/user-event@14.6.15
```

The Tailwind packages are safe to remove: there is no Tailwind or PostCSS config, and no stylesheet uses them. No code changes are needed.

**Done when:** the build, unit tests and e2e tests pass.

## Phase 2: TypeScript and ESLint

```sh
npm i -D -E typescript@6.0.3 typescript-eslint@8.79.0 eslint@10.17.0 @eslint/js@10.0.1 eslint-plugin-react-hooks@7.1.1 eslint-plugin-react-refresh@0.5.8 globals@17.15.1
```

**Why not TypeScript 7:** `typescript-eslint` 8.79.0 requires TypeScript below 6.1. Revisit when that changes.

The existing `tsconfig` and ESLint config files work unchanged. Both tools will now run and report real problems:

| Problem | Where | Fix |
|---|---|---|
| String refs (`ref="..."`) | `PetCard`, `AuthForm`, `PetCategoryFilter` | Use `React.createRef()`, or delete the ref if unused. This is also required for React 19 |
| Unused `React` import | `CartSidebar`, `Header` | Import only `useRef` |
| Explicit `any` (14 places) | `AuthForm`, `CartSidebar`, `Header`, `PetCard`, `PetCategoryFilter`, `CheckoutPage` | Add proper types, or delete unused refs |
| Unused variables | `e2e/cart.test.ts` | Delete them |
| `bg` is not a valid `Badge` prop | `CartSidebar`, `Header`, `PetCard`, `HomePage` | Leave these; phase 3 fixes them |
| `signup`, `login`, `logout` do not exist | `AuthForm` | Leave these; phase 4 fixes them |

`AuthForm` reads `this.emailInput.value`, but its string refs never set that field. Replacing them with `createRef` means reading `this.emailInput.current.value` instead.

**Done when:** lint reports no errors, and the only type errors left are the `Badge` and `AuthForm` ones above.

## Phase 3: Bootstrap and icons

`bootstrap` and `react-bootstrap` must be upgraded together.

```sh
npm i -E bootstrap@5.3.9 react-bootstrap@2.10.10 lucide-react@1.96.0
```

The code already uses Bootstrap 5 class names and props (`ms-auto`, `fw-bold`, `gap-2`, `bg="danger"`), which Bootstrap 4 ignores. That is why badges have no background colour and the Cart button is not right-aligned today. The upgrade should fix this without code changes.

**Expect the look to change.** Compare these at desktop and phone widths:

- Header: Cart button position, cart badge, and the collapsed menu on narrow screens
- Pet cards: badge colours and the spacing between rows
- Cart dialog: layout, close button, and full-screen mode on small screens
- Checkout: order summary and price details

The icons in use still exist in `lucide-react` 1.x, so no changes are needed there.

**Done when:** the `Badge` type errors are gone, e2e tests pass, and someone has reviewed the pages above.

## Phase 4: Supabase

**Decide first: keep or remove?** Only `AuthForm` uses Supabase, and nothing in the app renders `AuthForm`. If sign-in is not planned, delete `AuthForm.tsx` and `supabaseClient.ts` and run `npm uninstall @supabase/supabase-js`. Then skip the rest of this phase.

To keep it:

```sh
npm i -E @supabase/supabase-js@2.121.0
```

`AuthForm` calls methods that do not exist in the current version either, so it needs fixing in any case:

| Now | Version 2 |
|---|---|
| `const { user, error } = await supabase.auth.signup(...)` | `const { data, error } = await supabase.auth.signUp(...)` |
| `const { user, error } = await supabase.auth.login(...)` | `const { data, error } = await supabase.auth.signInWithPassword(...)` |
| `supabase.auth.logout()` | `supabase.auth.signOut()` |
| `user?.id` | `data.user?.id` |

`supabaseClient.ts` reads `process.env.REACT_APP_*`. Vite does not provide `process` in the browser, so this fails as soon as the file is loaded. Use `import.meta.env.VITE_SUPABASE_URL` and `import.meta.env.VITE_SUPABASE_KEY`, and rename the variables wherever they are set.

**Done when:** the type check passes with no errors. If you keep Supabase, also test sign-up, sign-in and sign-out against a real project.

## Phase 5: React 19

Highest risk. Go straight from 17 to 19: the app is small, and the direct upgrade worked in the trial. If something unexpected breaks, React 18.3 is a useful stop because it warns about APIs that 19 removes.

```sh
npm uninstall @testing-library/react @testing-library/react-hooks @testing-library/jest-dom @types/react @types/react-dom
npm i -E react@19.3.1 react-dom@19.3.1
npm i -D -E @types/react@19.3.4 @types/react-dom@19.3.0 @testing-library/react@16.3.3 @testing-library/dom@10.4.2 @testing-library/jest-dom@8.0.0
```

The second command prints peer dependency warnings but succeeds.

**Required changes**

1. In `src/main.tsx`, replace `ReactDOM.render`, which React 19 removed:

   ```tsx
   import { createRoot } from 'react-dom/client';

   createRoot(document.getElementById('root')!).render(
     <StrictMode>
       <App />
     </StrictMode>
   );
   ```

2. Confirm no string refs are left from phase 2. Any that remain stop the page from rendering.
3. In `test/cart.test.tsx` and `test/useLocalStorage.test.ts`, import `renderHook` and `act` from `@testing-library/react` instead of `@testing-library/react-hooks`.

**Recommended changes**

These still work in React 19, but the lifecycle methods are deprecated:

- `PetCard`: replace `componentWillMount` and `componentWillReceiveProps` by working out `inCart` from `cartItems` during render. This also fixes a bug where the button does not change to "Add More" after a pet is added.
- `AuthForm`: delete `componentWillReceiveProps`, which only logs.
- `PetCategoryFilter`: delete the component. Nothing uses it.

**Done when:** all unit and e2e tests pass, and someone has opened the production build (`npm run build`, then `npm run preview`) and completed an order.

## After the last phase

1. Run `npm audit fix`, then `npm audit`. The remaining critical finding is in `cross-spawn`, which ESLint pulls in. The fix updates only the lockfile.
2. Consider Dependabot or Renovate, so updates arrive in small steps.

## Rollback

Each phase is its own pull request, so revert that pull request and run `npm ci`. Revert in reverse order if later phases have already been merged.
