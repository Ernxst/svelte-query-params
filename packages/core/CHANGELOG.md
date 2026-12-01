# svelte-query-params

## 0.3.0

### Minor Changes

- 185233d: Require SvelteKit 3. The `sveltekit` adapter now imports `$app/env` and calls `goto` with `reset: false` in place of `keepFocus` and `noScroll`, so it no longer works on SvelteKit 2. The `svelte` peer range is now `^5.0.0`.
- 3bb8606: Require Node 22.17 or later. Node 20 has reached end of life and is no longer supported.
- 7d38c12: Validate with [Standard Schema](https://standardschema.dev) instead of bundled zod and valibot support. Any compliant library works, including zod 3.24+, zod 4, valibot 1 and ArkType, and `zod` and `valibot` are no longer dependencies or peer dependencies. A failed validation now throws a `SchemaValidationError` with the schema's `issues`, in place of `ZodError` or `ValiError`, and async schemas throw. The `ZodValidator` and `ValibotValidator` types are replaced by `SchemaValidator`.
- a1ebe1a: The `sveltekit` adapter now reads SvelteKit's reactive `page.url` instead of patching `window.history`, so the query params follow every SvelteKit navigation. Rapid updates, such as typing, now make one history entry per burst in place of one per keystroke, and URL changes made by calling `history.pushState` directly are no longer seen. Adapters can opt into this by setting `reactive: true` on their `browser` property.

## 0.2.5

### Patch Changes

- c8215d5: fix: persist changes when removing params

## 0.2.4

### Patch Changes

- b40f967: Bump minimum required svelte version

## 0.2.3

### Patch Changes

- b079db4: Add support for multi-value params

## 0.2.2

### Patch Changes

- ddc16f2: ### New Features

  - Query params can now be set on the server

  ### Breaking Changes

  - Removed the `hash` argument in the `save` method of the server handler in an adapter.

    - This is because the server will never receive the hash

  - Renamed the `dom` adapter to `browser` as the name fits better with what it does

  ### Fixes

  - The options the SvelteKit adapter takes is now exported
  - Add event listeners to window if `createUseQueryParams` is registered on the server first
  - Values in the "helpers" returned were previously not reactive
  - Ensure the `keys()` helper method returns the correct values when passing in a schema
  - The search string from the helpers now includes all query params, not just params defined in validators
  - Ensure all search params are persisted to browser/server, not just params defined in validators
  - The parsed query was allowing values not defined in validators to passthrough, now fixed
  - Fix valibot schema check now that minimum valibot version has been upgraded

## 0.2.1

### Patch Changes

- 06cd15f: (breaking) Server-side fixes

  ### Bug Fixes

  - The SvelteKit adapter no longer reads from the `page` store as this cannot be subscribed to on the server

  ### Breaking Changes

  - Restructure adapter API
    - The server handler no longer needs to read and return the current URL
    - The browser handler must now return the full URL/location instead of just the search string and hash
  - The returned function from `createUseQueryParams` now requires a `URL | Location` param
    - This was only really required on the server, but was also required on the client too so usage of the hook does differ between server and client.
    - If needed, consumers can create a client wrapper around it which will pass `window.location` or the URL from the page store

  ### Internals

  - remove `console.log` - not sure if a Svelte upgrade fixed things or this refactor did, but it is (thankfully) no longer needed

## 0.2.0

### Minor Changes

- 142bd13: (breaking): Upgrade minimum supported node, SvelteKit and Valibot versions

  - Most of this release is updating its internals with no updates to existing behaviour, excluding the version requirements above

## 0.1.0

### Minor Changes

- [`c9ecf16`](https://github.com/Ernxst/svelte-query-params/commit/c9ecf16df563e1af0b386e17d125f922a5ed83d6) Thanks [@Ernxst](https://github.com/Ernxst)! - Restructure API usage

## 0.0.2

### Patch Changes

- [`3f9f374`](https://github.com/Ernxst/svelte-query-params/commit/3f9f3743c778d08d86fb30647793b52ca6d0159f) Thanks [@Ernxst](https://github.com/Ernxst)! - release
