# @themislib/svelte

Svelte 5 store adapter for `@themislib/core`. Wraps the framework-agnostic
`StoreRuntime` in a Svelte-readable `Store` whose selectors return Svelte
readable values.

## What's inside

- `Store` — the Svelte-readable store (selectors return Svelte `Readable`).
- `useInitStore` / `useRunSaga` — component lifecycle helpers.
- `getDispatch` — Svelte context helper for dispatching from components.
- Svelte architecture ESLint rules and AI skills.

## Install

```sh
npm install @themislib/core @themislib/svelte
```

## Quick start

```svelte
<script>
  import { Store, useInitStore } from '@themislib/svelte';

  const counter = (state = 0, action) =>
    action.type === 'counter/set' ? action.payload : state;

  const store = new Store({ counter });
  useInitStore(store);

  const count = store.createSelector((state) => state.counter);
</script>

<button on:click={() => store.dispatch({ type: 'counter/set', payload: $count + 1 })}>
  {$count}
</button>
```
