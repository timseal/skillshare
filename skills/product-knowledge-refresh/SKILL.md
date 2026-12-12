---
name: product-knowledge-refresh
description: Refresh or extend the Jira-sourced product/business knowledge base at gitlab.med.upenn.edu/product-knowledge/. Use when asked to update the product knowledge base, pull latest Jira stories into the KB, map a new repo to its Jira project, or add a new app's business-context file.
allowed-tools: Bash, Read, Glob, Grep, Task
argument-hint: "[app-name] or 'all' or 'remap'"
---

# Product Knowledge Refresh

Maintains `/Users/timand/src/gitlab.med.upenn.edu/product-knowledge/` — a
business-context knowledge base built from Jira user stories, layered on top
of the code-level `codebase-knowledge.md`. This bridges "what the code does"
(codebase-knowledge.md) with "why it does it" (Jira history).

## Directory layout

```
product-knowledge/
  mapping.md          # repo -> Jira project key mapping + rationale
  projects/*.jira      # cached `jira issue list --plain` dumps, one per Jira key
  apps/*.md           # synthesized per-app business-context files
  apps/README.md      # index of app files
```

## When to use

- User asks to "update/refresh the product knowledge base"
- User asks to add Jira context for a new/unmapped app
- User asks "what does app X actually do" and apps/X.md doesn't exist or is stale
- A new repo appears in the workspace with no entry in mapping.md

## Workflow

### 1. Determine scope from `$ARGUMENTS`

- `all` or empty: refresh every app already in `mapping.md`
- an app/repo name: refresh just that app (add mapping first if missing)
- `remap`: re-derive the full repo↔Jira mapping from scratch (rare; only if
  the workspace has changed significantly)

### 2. Re-derive or confirm the mapping (skip if just refreshing existing apps)

For an unmapped repo, find its Jira project by ticket-prefix frequency in git history:

```bash
git -C <repo> log --all --format="%s %b" | grep -oE '\b[A-Z]{2,10}-[0-9]+\b' | sed -E 's/-[0-9]+//' | sort | uniq -c | sort -rn | head
```

Cross-reference the top prefix(es) against `jira project list` output to get
the full project name. Ignore `NPIN` (PMACS Infrastructure/Next) as a signal —
it's cross-cutting team infra work, not app-specific.

**If the top prefix is ambiguous or evenly split between projects, or a repo
has near-zero ticket references, STOP and ask the user** — do not guess.
Some repos legitimately have no owning Jira project (pure tooling/gems) or
span multiple projects as a hub app; note this explicitly in mapping.md
rather than forcing a false 1:1 mapping.

Update `mapping.md` with the new row(s) and reasoning.

### 3. Pull Jira data

For projects already cached under `projects/*.jira`, run
`python3 tools/refresh_jira.py` from the product-knowledge directory. It
refreshes the newest 100 summary rows per project and also fetches the
**complete rendered issue text** (`jira issue view --plain --comments 0`)
for the newest **10 Story-type issues by creation date** in each project,
saved in separate files at `projects/stories/<PROJECT>/<ISSUE>.txt` (for
example `projects/stories/NFNA/NFNA-7.txt`). Do not use `--reverse` for this
selection: Jira CLI's default `created DESC` is newest first. Use
`--details-only` to fetch story text without replacing existing summary
caches, or `--project <KEY>` to select a cached project.

For a newly mapped project with no cache file yet, bootstrap its
`projects/<KEY>.jira` file with the command below, then use the refresh
script to fetch the recent full-text stories as well:

```bash
jira issue list -p <KEY> --plain --no-headers \
  --columns TYPE,KEY,SUMMARY,STATUS --order-by created \
  --paginate "0:100" > product-knowledge/projects/<KEY>.jira
```

Pagination is capped at 100 per call (`jira` CLI limit: `<from>:<limit>`,
limit must be 1-100). **Known quirk**: in the tested `jira-cli` version,
passing an offset beyond the project's total issue count (e.g.
`--paginate "100:100"` on a project with only 100 issues) silently returns
page 1 again instead of an empty result — always dedupe by the KEY column
after fetching multiple pages:

```bash
awk '!seen[$2]++' product-knowledge/projects/<KEY>.jira > /tmp/dedupe.jira \
  && mv /tmp/dedupe.jira product-knowledge/projects/<KEY>.jira
```

For projects with more than 100 issues, fetch additional pages and
concatenate, then dedupe:

```bash
jira issue list -p <KEY> --plain --no-headers \
  --columns TYPE,KEY,SUMMARY,STATUS --order-by created \
  --paginate "100:100" >> product-knowledge/projects/<KEY>.jira
```

Repeat with `200:100`, `300:100`, etc., then dedupe. Stop once a fetched
page is identical to the previous one (real end of results) or you've
captured enough recent history (200-300 unique rows is usually sufficient —
older tickets add diminishing value).

For incremental refreshes of an already-cached project, prefer `--updated`
or `--created-after` filters to pull only new/changed tickets instead of
re-fetching everything:

```bash
jira issue list -p <KEY> --plain --no-headers \
  --columns TYPE,KEY,SUMMARY,STATUS --order-by created \
  --updated-after <last-refresh-date> --paginate "0:100"
```

Merge new rows into the existing raw file (dedupe by KEY column).

### 4. Synthesize the per-app file

Read (in this order):
1. `product-knowledge/mapping.md` — confirm which raw file(s) belong to this app
2. `codebase-knowledge.md` — pull the relevant domain-model/workflow section
   for code↔story cross-referencing
3. `product-knowledge/projects/<KEY>.jira` (and any sibling projects for hub apps)

Write/update `product-knowledge/apps/<app-name>.md` with this structure
(see existing files in that directory for calibration — iditarod.md and
emc-suite.md are the reference examples for tone and depth):

```markdown
# <App Name> — Jira: <KEY(s)>

**Repo**: `<group>/<repo>`
**Jira project**: <KEY> — "<full project name>"

## Business purpose (from Jira, in user language)
<what the app does for real users, in plain terms>

## Key actors
<roles/personas that appear in story text, e.g. "As a Faculty Coordinator...">

## Feature timeline (condensed from N stories)
<4-8 thematic groups, NOT a ticket-by-ticket list, each with representative
ticket keys as evidence>

## Business rules captured directly in story text
<hard validation rules, required-field logic, approval thresholds — quoted
or closely paraphrased from ticket summaries, these are the highest-value
findings>

## Code ↔ story mapping
<cross-reference against codebase-knowledge.md domain models/workflows>

## Open threads / things worth knowing
<Withdrawn = descoped features, Pushed = deferred, ongoing rewrites/migrations
inferable from ticket language and status>
```

Use ticket STATUS semantics: **Accepted** = shipped, **Pushed** = deferred,
**Withdrawn** = descoped, **Open/Waiting** = not started or in progress.

For multiple apps, delegate the actual writing to a background `general-purpose`
Task agent (or several in parallel, one per app) rather than writing every
file inline — this is repetitive synthesis work well-suited to delegation.
Give each agent the full context above plus explicit output path.

### 5. Update the index

After adding/updating any app file, refresh `product-knowledge/apps/README.md`
with a one-line description per file.

### 6. Rebuild the semantic search index

Any file changes in step 4/5 make the embedding index stale. Rebuild it —
indexing is incremental (only changed/new/removed files are re-chunked, and
unchanged chunk text is reused via a content-hash embedding cache instead of
re-calling the model), so it's cheap to run after every refresh:

```bash
source /Users/timand/src/gitlab.med.upenn.edu/product-knowledge/tools/.venv/bin/activate
python3 /Users/timand/src/gitlab.med.upenn.edu/product-knowledge/tools/kb_embed.py index --api-key <OMLX_API_KEY>
```

This requires the local omlx embeddings server running at
`http://localhost:11435`. Ask the user for the API key if not already known
(don't guess or reuse a key from an unrelated context). If the server is
unreachable, skip this step and note it in the final report — the raw
markdown files remain the source of truth either way.

### 7. Report back

Summarize: which files were added/updated, any notable new business rules
discovered, any repos that still lack a confident Jira mapping.

## Notes

- Never delete `projects/*.jira` cache files — they're the audit trail for how a
  synthesized claim in `apps/*.md` was derived.
- `mapping.md` is the source of truth for app→Jira relationships; keep it
  in sync with any new findings.
- This knowledge base is deliberately separate from `codebase-knowledge.md`
  (code-level facts) — don't merge them; they answer different questions
  ("how is it built" vs "why does it work this way").
- If `jira-cli` auth fails or a project key returns zero results, report
  that clearly rather than silently writing an empty/stale file.
