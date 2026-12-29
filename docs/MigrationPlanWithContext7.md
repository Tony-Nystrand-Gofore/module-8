# Dependency Migration Plan (with Context7)

Versions checked against npm on 2026-12-29. Breaking changes come from the library documentation in Context7 and are listed under [Sources](#sources).

## Summary

Upgrade every dependency to its latest version in five phases, one pull request each. The one exception is TypeScript, which stops at 6.0.3 because `typescript-eslint` supports only versions below 6.1.

- **Biggest risk:** React 19 removes string refs, which `PetCard` still uses. If they are left in, the page is empty even though the build and unit tests pass. Only the e2e tests catch it.
- **Do first:** move CI from Node 20 to Node 24. Several target versions no longer support Node 20.
- **Security:** `npm audit` reports 10 vulnerabilities today (2 critical, 3 high, 5 moderate). It reports 0 after all phases and a final `npm audit fix`.
- **Decision needed before phase 4:** keep Supabase or remove it? Only `AuthForm` uses it, and nothing in the app shows `AuthForm`.

## Trial results

Each phase was tried in a separate copy of the project, on Windows with Node 24.22.1 and Google Chrome. The e2e tests ran against production builds.

| State | Type errors | Lint | Unit tests | E2e tests |
|---|---|---|---|---|
| Today | 78 | Does not start | 17 of 17 | 18 of 18 |
| Phase 1 packages | 78 | Does not start | 17 of 17 | 18 of 18 |
| Phases 1–2 packages, no code changes | 13 | 16 errors | 17 of 17 | 18 of 18 |
| Phases 1–3 packages, no code changes | 9 | 16 errors | 17 of 17 | 18 of 18 |
| Phases 1–4 with their code changes | 0 | 0 errors | 17 of 17 | 18 of 18 |
| Phases 1–5, string refs left in | 12 | 16 errors | 17 of 17 | **1 of 18** |
| Phases 1–5 with all code changes | 0 | 0 errors | 17 of 17 | 18 of 18 |

**Not tested:** Supabase sign-in against a real project, phone-sized layouts, other browsers, and CI on Linux.

## Target versions

| Package | Current | Target | Phase |
|---|---|---|---|
| `tailwindcss` | 3.3.6 | Remove (unused) | 1 |
| `autoprefixer` | 10.4.16 | Remove (unused) | 1 |
| `postcss` | 8.5.28 | Remove (Vite brings its own) | 1 |
| `@typescript-eslint/eslint-plugin`, `@typescript-eslint/parser` | 6.11.0 | Remove (replaced by `typescript-eslint`) | 1 |
| `vite` | 8.3.1 | 8.4.6 | 1 |
| `@vitejs/plugin-react` | 6.1.1 | 6.4.0 | 1 |
| `vitest`, `@vitest/coverage-v8` | 5.0.2 | 5.1.2 | 1 |
| `jsdom` | 22.1.0 | 31.3.0 | 1 |
| `@playwright/test` | 1.64.1 | 1.66.1 | 1 |
| `@testing-library/user-event` | 14.5.1 | 14.6.15 | 1 |
| `typescript` | 4.9.5 | 6.0.3 (latest is 7.1.2) | 2 |
| `typescript-eslint` | Missing | 8.79.0 | 2 |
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
| `@testing-library/react-hooks` | 8.0.1 | Remove (replaced by `@testing-library/react`) | 5 |

## Before you start

1. **Commit the current work** so each phase starts from a clean state.
2. **Use Node 24.15 or later**, locally and in CI. In `.github/workflows/1-step.yml`, change `node-version` from `'20'` to `'24'`. `vitest`, `jsdom`, `@supabase/supabase-js` and `jest-dom` all need Node 22 or later, and `jsdom` sets the 24.15 minimum.
3. **Add unit tests to CI**, which today runs only the build and e2e tests. Add lint after phase 2 and the type check after phase 4, once they pass.

On Windows, run the unit tests from a path with an uppercase drive letter (`C:\...`). From `c:\...` both test files fail to load.

## Phase 1: Clean-up and test tools

Low risk. No code changes. Fixes the Vite security problems.

```sh
npm uninstall tailwindcss autoprefixer postcss @typescript-eslint/eslint-plugin @typescript-eslint/parser
npm i -D -E vite@8.4.6 @vitejs/plugin-react@6.4.0 vitest@5.1.2 @vitest/coverage-v8@5.1.2 jsdom@31.3.0 @playwright/test@1.66.1 @testing-library/user-event@14.6.15
```

Tailwind is safe to remove: the project has no Tailwind or PostCSS config, and no stylesheet uses it. If you want Tailwind later, add version 4 with its `@tailwindcss/vite` plugin. It does not need `autoprefixer`.

**Done when:** the build, unit tests and e2e tests pass.

## Phase 2: TypeScript and ESLint

Medium effort. The upgrade makes both tools work again, and they then report existing problems.

```sh
npm i -D -E typescript@6.0.3 typescript-eslint@8.79.0 eslint@10.17.0 @eslint/js@10.0.1 eslint-plugin-react-hooks@7.1.1 eslint-plugin-react-refresh@0.5.8 globals@17.15.1
```

**Config changes**

- The `tsconfig` files work unchanged. They use none of the options that TypeScript 6 deprecates.
- `eslint.config.js` still works, but `tseslint.config()` is deprecated. Replace it with ESLint's own helper:

  ```js
  import { defineConfig } from 'eslint/config';

  export default defineConfig(
    { ignores: ['dist'] },
    {
      extends: [js.configs.recommended, tseslint.configs.recommended],
      // the rest is unchanged
    }
  );
  ```

- `eslint-plugin-react-hooks` 7 turns on the React Compiler rules by default. They report nothing in this project today.

**Code changes**

| Problem | Where | Fix |
|---|---|---|
| String refs (`ref="..."`) | `PetCard`, `PetCategoryFilter` | Delete them; nothing reads them |
| String refs | `AuthForm` | Use `React.createRef<HTMLInputElement>()` and read `this.emailInput.current?.value` |
| Explicit `any` (14 places) | `AuthForm`, `CartSidebar`, `Header`, `PetCard`, `PetCategoryFilter`, `CheckoutPage` | Add the element type, or delete the unused ref |
| Unused `React` import | `CartSidebar`, `Header` | Import only `useRef` |
| Unused variables | `e2e/cart.test.ts` | Delete `cartIcon` (line 8) and `petName` (line 81) |

Search for `ref="` to find every string ref. The type check does not report the one in `PetCategoryFilter` until React 19.

**Done when:** lint reports 0 errors and only 7 type errors are left: 4 about `bg` on `Badge` (phase 3) and 3 in `AuthForm` (phase 4). One lint warning about fast refresh in `CartContext.tsx` is harmless.

## Phase 3: Bootstrap and icons

Low effort, but it visibly changes the app. Upgrade `bootstrap` and `react-bootstrap` together, because React-Bootstrap 2 is built for Bootstrap 5.

```sh
npm i -E bootstrap@5.3.9 react-bootstrap@2.10.10 lucide-react@1.96.0
```

No code changes are needed. The code already uses Bootstrap 5 names such as `ms-auto`, `fw-bold`, `gap-2` and `<Badge bg="...">`, which Bootstrap 4 ignores. The upgrade therefore fixes several visual faults:

| Area | Today | After |
|---|---|---|
| Cart button | Next to the category links | Right-aligned |
| Cart count | Plain number on top of the icon | Red badge on the corner of the button |
| Category and "pets available" badges | Plain text | Coloured badges |
| Pet card rows | Touching | Spaced apart |
| Prices and headings | Normal weight | Bold |

Two things to check in the review:

- **Cart dialog background:** `src/index.css` sets `--bs-body-bg`, which Bootstrap 5 also uses for dialogs. The dialog is now very light grey instead of white. Change it if that is not wanted.
- **Phone width:** check the collapsed menu and the full-screen cart dialog, which were not tested in the trial.

`lucide-react` 1 removes brand icons such as GitHub and Slack. This app uses none of them.

**Done when:** the 4 `Badge` type errors are gone, the e2e tests pass, and someone has approved the new look.

## Phase 4: Supabase

**Option A: remove it.** Recommended if sign-in is not planned.

1. Delete `src/components/AuthForm.tsx` and `src/services/supabaseClient.ts`.
2. Run `npm uninstall @supabase/supabase-js`.

**Option B: keep it.**

```sh
npm i -E @supabase/supabase-js@2.121.0
```

`AuthForm` calls methods that do not exist in version 1 either, so sign-in cannot work today. Update the calls:

| Now | Version 2 |
|---|---|
| `const { user, error } = await supabase.auth.signup(...)` | `const { data, error } = await supabase.auth.signUp(...)` |
| `const { user, error } = await supabase.auth.login(...)` | `const { data, error } = await supabase.auth.signInWithPassword(...)` |
| `supabase.auth.logout()` | `supabase.auth.signOut()` |
| `user?.id` | `data.user?.id` |

If the server cannot be reached, `signOut()` returns an error and the user stays signed in. Use `signOut({ scope: 'local' })` if the button should always sign out this device.

**Fix the settings too.** `supabaseClient.ts` reads `process.env.REACT_APP_*`, which Vite does not support in browser code:

- In development, the file crashes with `process is not defined`.
- In a production build there is no error, but the settings are ignored and the app uses `https://example.supabase.co`.

Read `import.meta.env.VITE_SUPABASE_URL` and `import.meta.env.VITE_SUPABASE_KEY` instead, and rename the variables wherever they are set. `VITE_` variables are visible to anyone using the app, so use only the public key, never the service role key.

**Done when:** the type check reports 0 errors. For option B, also test sign-up, sign-in and sign-out against a real project.

## Phase 5: React 19

Highest risk. Go straight from 17 to 19, which worked in the trial. If something unexpected breaks, use React 18.3 as a temporary step, because it warns about what 19 removes.

```sh
npm uninstall @testing-library/react-hooks
npm pkg set "dependencies.react=19.3.1" "dependencies.react-dom=19.3.1" "devDependencies.@types/react=19.3.4" "devDependencies.@types/react-dom=19.3.0" "devDependencies.@testing-library/react=16.3.3" "devDependencies.@testing-library/dom=10.4.2" "devDependencies.@testing-library/jest-dom=8.0.0"
npm install
```

These packages depend on each other's versions, so the commands update them in one step. npm prints one `ERESOLVE` warning but the install succeeds.

**Required changes**

1. Check that no string refs are left: searching `src` for `ref="` must find nothing.
2. In `src/main.tsx`, replace `ReactDOM.render`, which React 19 removed:

   ```tsx
   import { createRoot } from 'react-dom/client';

   createRoot(document.getElementById('root')!).render(
     <StrictMode>
       <App />
     </StrictMode>
   );
   ```

3. In `test/cart.test.tsx` and `test/useLocalStorage.test.ts`, import `renderHook` and `act` from `@testing-library/react`.
4. In `test/setup.ts`, import `@testing-library/jest-dom/vitest`, the documented import for Vitest.

**Recommended changes**

`componentWillMount` and `componentWillReceiveProps` still work in React 19, but a future version will drop these names.

- **`PetCard`:** delete both methods and work out `inCart` in `render`. This also fixes a bug: today the button never changes to "Add More" after a pet is added.

  ```tsx
  const { pet, cartItems = [] } = this.props;
  const inCart = cartItems.some((item) => item.pet.id === pet.id);
  ```

- **`AuthForm`:** delete `componentWillReceiveProps`, which only writes to the log.
- **`PetCategoryFilter`:** delete the component, since nothing uses it. To keep it, move the logic to `componentDidUpdate`.

**Done when:** all checks pass, including the e2e tests against a production build, and someone has completed an order in the browser.

## After the last phase

Run `npm audit fix`, then `npm audit`. The fix updates `cross-spawn`, the last known vulnerability, and changes only the lockfile. Run all checks once more.

## Rollback

Revert the phase's pull request and run `npm ci`. If later phases are already merged, revert those first.

## Sources

Documentation read through Context7:

| Topic | Context7 library | Used for |
|---|---|---|
| React | `/reactjs/react.dev` | Removed APIs, `createRoot`, deprecated lifecycle methods |
| React hooks lint plugin | `/react/react` | Version 7 presets |
| React-Bootstrap | `/react-bootstrap/react-bootstrap` | Version 2 migration guide |
| Bootstrap | `/websites/getbootstrap` | Version 5.3 migration guide |
| Supabase | `/supabase/supabase-js` | Version 2 sign-in methods, `signOut` behaviour |
| Vite | `/vitejs/vite` | Environment variables |
| Vitest | `/vitest-dev/vitest` | Version 5 requirements |
| TypeScript | `/microsoft/typescript-website` | Version 6 deprecations and new defaults |
| ESLint | `/eslint/eslint` | Version 10 migration guide |
| typescript-eslint | `/typescript-eslint/typescript-eslint` | `defineConfig`, supported TypeScript versions |
| Testing Library | `/testing-library/testing-library-docs`, `/testing-library/jest-dom` | `renderHook`, Vitest import |
| jsdom | `/jsdom/jsdom` | Node requirement |
| Lucide | `/lucide-icons/lucide` | Version 1 migration guide |
| Tailwind CSS | `/tailwindlabs/tailwindcss.com` | Version 4 set-up |

Not from Context7: version numbers and Node requirements were also checked in the npm registry, and security findings come from `npm audit`. `eslint-plugin-react-refresh`, `globals`, `user-event`, `@vitejs/plugin-react` and Playwright were not looked up in Context7; the trial covered them.
