# Feature Flags

worth has a small feature-flag system for rolling changes out gradually. It currently defines no flags: every feature that shipped behind one is now permanent and its flag has been removed. That includes the monthly check-in, Annual Review, Category Budget Targets, the data safety net, the import wizard and the modern design system. The machinery stays so the next gradual rollout has somewhere to start.

## The registry

Flags live in `src/flags/flagDefinitions.ts`, which is empty today:

```ts
export const FLAGS: Record<string, FlagDefinition<FlagType>> = {}
```

A test checks that `flagDefinitions.ts` and `feature-flags.json` list the same flag ids. Flags marked `temporary` are meant to be deleted once the rollout is done.

## How a flag is resolved

`useFlag(FLAGS.MY_FLAG)` returns a boolean. Resolution order, first match wins:

1. **Local override**, stored in `localStorage` as `flag-overrides`.
2. **Rollout config**. For boolean flags with a `percentage`, a stable hash of the flag id plus a random per-browser `flag-client-id` decides whether this browser is in the rollout. Otherwise a fixed `value` is used.
3. **Default** from the definition.

## The rollout file

The rollout config is `feature-flags.json` at the repository root on `main`:

```json
{
  "version": 1,
  "updatedAt": "2026-11-22T19:35:43.000Z",
  "flags": {}
}
```

At startup `FlagProvider` makes one anonymous `GET` to the GitHub Contents API for that file. The result is cached in `flag-rollout-cache`. If the request fails or is rate limited, the cache is used, and without a cache every flag falls back to its default. See [Privacy and Data](Privacy-and-Data) for what this request does and does not reveal.

`FlagProvider` accepts an optional `adminToken` that enables authenticated reads and writes of the rollout file and the admin pane in Settings. The app does not currently pass one.

## Adding a flag

1. Add `defineFlag('my-flag', {...})` to `FLAGS`.
2. Read it with `useFlag(FLAGS.MY_FLAG)`.
3. Add it to `feature-flags.json` with a `percentage` or `value` when you want to roll it out remotely.
4. Cover both states in tests.
5. When the rollout is done, delete the flag, its branches and its entry in `feature-flags.json`.

The longer design is in `docs/specs/feature-flags-architecture.md`, which is still marked **Draft**; this page reflects the code as shipped.
