# Evals

Agent evals for Next.js. Each eval is a small Next.js app + a prompt + assertions. We run the prompt through a coding agent in a remote sandbox and check what it wrote.

The point: find places where agents get Next.js wrong because their training data is stale, then fix it by shipping better docs in the `next` package itself.

## One-time setup

Needs Vercel sandbox access (internal — if you're not on the `vercel-labs` team, you can still write evals and run `--dry`, just not execute them).

```bash
# Vercel CLI, if you don't have it: npm i -g vercel
vc link       # at repo root, pick vercel-labs team
vc env pull   # writes .env.local to repo root
```

## Writing an eval

Copy an existing fixture. Take the next free number — gaps are fine.

```bash
cp -r evals/evals/agent-034-async-cookies evals/evals/agent-042-your-thing
```

Then edit three files:

**`PROMPT.md`** — what you'd type into the agent. Describe the goal, not the API. If the prompt says "use `unstable_instant`" the eval is pointless — you're testing whether the agent can find it.

**`EVAL.ts`** — vitest assertions against files the agent wrote. Regex the source, don't run it.

```ts
import { expect, test } from 'vitest'
import { readFileSync } from 'fs'
import { join } from 'path'

const page = readFileSync(join(process.cwd(), 'app/page.tsx'), 'utf-8')

test('uses the new API', () => {
  expect(page).toMatch(/export const unstable_instant\b/)
})

test('did not hallucinate a plausible-sounding alternative', () => {
  expect(page).not.toMatch(/export const prefetch\b/)
})
```

**`app/`** (or `pages/`) — the starting state. Give the agent something to edit, not a blank slate.

`package.json` needs a `build` script. `next.config.ts` and `tsconfig.json` stay unless your feature requires specific config.

## Running

```bash
pnpm eval agent-042-your-thing
```

This runs two variants in parallel and prints pass/fail for each:

```
✗ baseline/agent-042-your-thing   (81s)
✓ agents-md/agent-042-your-thing  (200s)
```

`agents-md` drops an AGENTS.md into the sandbox telling the agent to check `node_modules/next/dist/docs/` first. `baseline` doesn't. That's the whole difference — same prompt, same model, one extra file. If `agents-md` passes and `baseline` doesn't, the bundled docs are doing their job.

A run takes ~2–5 min and uses sandbox credits. Check `--dry` first:

```bash
pnpm eval agent-042-your-thing --dry
```

This validates the fixture, shows what would run, and exits — no sandbox.

Full transcripts land in `evals/results/<variant>/<timestamp>/<eval>/run-1/`. Grep `transcript-raw.jsonl` to see exactly what the agent did.

## When to rebuild

`pnpm eval` packs `packages/next/dist/` as-is — it doesn't build. Getting a change into the sandbox is two hops: source → `dist/` (build) → tarball → sandbox (eval).

| You changed                          | Before running `pnpm eval`           |
| ------------------------------------ | ------------------------------------ |
| `packages/next/src/**` or `docs/**`  | `pnpm --filter=next build`           |
| Only `PROMPT.md` / `EVAL.ts` / `app/` | Nothing — add `NEXT_SKIP_PACK=1` to skip the ~30s pack too |
| Unsure                               | `pnpm --filter=next build`           |

`pnpm eval` errors if `dist/` is missing entirely, but won't catch a stale one.

## Iterating on EVAL.ts without burning sandbox runs

The agent's output is saved under `results/`. Point your assertions at a previous run while you tune the regex:

```bash
cd evals/results/baseline/<timestamp>/agent-042-your-thing/run-1/outputs
npx vitest run ../../../../../evals/agent-042-your-thing/EVAL.ts
```

Once `EVAL.ts` is right, do a real run to confirm.

## Worked example: `unstable_instant`

For reference — how this played out for a real feature. `unstable_instant` is a segment config export newer than any model's training, and had no docs.

**Wrote the eval.** Prompt: "`/dashboard` should feel instant on client-side navigation — configure the page so Next.js knows it must produce a static shell for prefetching." `EVAL.ts` checked for `export const unstable_instant = { prefetch: 'static' }` and guarded against `<Link prefetch>`, `export const prefetch`, and `instant` without the `unstable_` prefix.

**Ran it. Both failed.**

| Variant   | Time | What it tried                                                                                               |
| --------- | ---- | ----------------------------------------------------------------------------------------------------------- |
| baseline  | 81s  | `export const experimental_ppr = true` — real API, but deprecated. Build broke.                             |
| agents-md | 294s | Read 15 doc files in `dist/docs/` — prefetching, route-segment-config, loading. Found nothing. Tried `export const dynamic`. |

The agent went looking (3.6× longer). Just found nothing.

**Wrote the doc.** `docs/01-app/03-api-reference/03-file-conventions/unstable_instant.mdx` with `version: draft` in frontmatter — `draft` keeps it off nextjs.org while still bundling it into `dist/docs/`.

**Rebuilt, reran.**

| Variant   | Time | What it tried                                                                     |
| --------- | ---- | --------------------------------------------------------------------------------- |
| baseline  | 137s | Still `experimental_ppr`. Still broken.                                           |
| agents-md | 200s | Read `unstable_instant.mdx`. Wrote the right export. **Passed.**                  |

Baseline stays red, agents-md flips green — the doc did it, not noise.

**Committed the eval and the doc together.** The eval is the regression test: if someone rewrites that doc in a way that stops helping agents, `pnpm eval --all` catches it.

## Layout

```
evals/
├── evals/agent-*/   # fixtures
├── lib/setup.ts     # uploads tarball + writes AGENTS.md — you won't touch this
├── experiments/     # generated per-run, gitignored
├── .tarballs/       # packed next, gitignored
└── results/         # transcripts + outputs, gitignored
```

Sandbox tokens live in `.env.local` at the repo root (from `vc env pull`).
