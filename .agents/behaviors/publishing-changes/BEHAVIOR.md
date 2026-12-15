---
name: publishing-changes
description: Build, commit, and deploy changes to the site safely — the build must pass, and publishing a post or pushing to the deploy branch needs author approval.
---

# Publishing changes

How an agent commits and ships changes in this repository.

## Intent

Get reviewed, building changes onto the live site without shipping broken pages
or publishing drafts prematurely. The deploy branch is auto-deployed by
Cloudflare Pages, so what lands there goes public.

## Evidence

- Output of `pnpm build` — the single source of truth for "does it work".
- `git status` / `git diff` — what is actually about to be committed.
- Whether the change publishes content: a new post, or flipping `draft: false`.
- Output of `pnpm blyg:sync` — which blyg versions or withdrawals it recorded
  in `src/blyg/ledger.json`.
- The live-record review (Execution step 1): each dated or status claim in
  the posts it covers, checked against its source as it reads today.

## Decision

- **Never push a failing build.** `pnpm build` must complete cleanly first.
- **Publishing is author-gated.** Do not flip `draft: true` → `false`, and do
  not push to the deploy branch, without explicit author approval.
- **Blyg versions are public promises.** Every sync of a changed published
  article mints a new version that subscribers see, and withdrawals are
  permanent endcaps. Sync once per intended publish, not after every edit, and
  never hand-edit or delete ledger entries or published `blygId`s.
- **Every deploy reviews the live record first.** Before anything that
  deploys, check the facts that age (release statuses, dates, "is joining",
  "planned for") in the posts being shipped and in every other live post in
  the same series. Fix what has gone stale before the deploy, not after.
- **Corrections are visible.** Never silently rewrite a published claim.
  Strike out the old text and put the new value next to it
  (`~~Private Preview~~ Beta`), set `updatedDate`, and add the new source to
  the post's `## Sources`.
- Commit scope should be coherent: one post or one logical change per commit.
- Don't commit `dist/`, `node_modules/`, or `.astro/` (already gitignored).

## Execution

1. Review the live record. List the posts being shipped, plus the other
   live posts that share their series tag (for example `lakebase-series`).
   Grep those posts and all other live posts for status words (GA,
   generally available, Beta, Preview, release candidate, "joining",
   "planned"). Re-check each hit against its source by fetching the raw
   HTML: summarizing fetch tools paraphrase. Fix stale claims as above. Put
   the corrections in their own PR and merge it before the deploy, so each
   publish PR still carries one article.
2. If published content changed, run `pnpm blyg:sync` and review what it
   recorded.
3. `pnpm build` → confirm it passes (it fails if the ledger is out of date).
4. `git status` and review the diff; stage only intended files, including
   `src/blyg/ledger.json` and any `blygId` lines sync added.
5. Write a clear commit message describing the change.
6. Push only when the author has approved publishing. Cloudflare Pages rebuilds
   from the deploy branch automatically; verify the live URL afterward.

## Recovery

- **Build fails:** fix it before committing. Do not use `--no-verify` or
  comment out code to force a green build.
- **Build says the blyg ledger is out of date:** run `pnpm blyg:sync`; don't
  edit `ledger.json` by hand to silence it.
- **Pushed something wrong:** tell the author immediately; revert the commit and
  push the revert rather than force-pushing over history.
- **Unsure whether a change should go live:** leave it as a draft / local commit
  and ask.
- **A source for a status claim can't be opened or no longer mentions it:**
  flag it to the author. Don't change the claim until there's a source for
  the new value.
